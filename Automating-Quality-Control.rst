.. _automating_quality_control:

Automating quality control
==========================

Firely Terminal is a .NET command line tool, so it runs on any CI/CD platform that can install a
.NET tool. That makes it a practical way to run :ref:`Quality Control <quality_control>` on your
FHIR project on every push or pull request: resolve the dependencies, validate every resource in the
project against its profiles, and fail the build when something is wrong.

This page covers what your repository needs for it to work, how to make the build actually fail, and
complete examples for GitHub Actions and Azure DevOps. The same commands run on your own machine, so
you can reproduce a red build locally.

Prerequisites
-------------

A ``package.json`` in the repository root
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

This is where ``fhir restore`` gets the FHIR version and the profile packages that validation
resolves against. Without it Firely Terminal has nothing to restore and cannot validate:

.. code-block:: json

    {
      "name": "my.ig",
      "version": "1.0.0",
      "author": "My Organization",
      "fhirVersions": ["4.0.1"],
      "dependencies": {
        "hl7.fhir.r4.core": "4.0.1",
        "fhir.r4.ukcore.stu2": "2.0.1"
      }
    }

From Firely Terminal 4.0.0 the ``minimal`` and ``recommended`` series also check this file itself. A
``package.json`` without an ``author``, without a FHIR core package such as ``hl7.fhir.r4.core`` in
its dependencies, or with a name that is not at least two segments separated by a dot (``my.ig``)
fails the check. A missing ``jurisdiction`` gives a warning.

Keep ``dependencies`` in sync with what your profiles actually reference. An unresolved dependency
makes validation report false errors rather than fail loudly, which is the most confusing way for a
pipeline to be wrong. Failing early on a missing ``package.json`` is worth the three lines:

.. code-block:: Bash

     if [ ! -f package.json ]; then
       echo "package.json not found in the repo root - Firely Terminal needs it to resolve dependencies."
       exit 1
     fi

Choosing a rule series
^^^^^^^^^^^^^^^^^^^^^^

**The series you run decides whether validation happens at all.**

.. list-table::
   :header-rows: 1
   :widths: 22 20 58

   * - Series
     - Validates?
     - What it does
   * - ``free``
     - **No**
     - Parsing, a mandatory id on every resource, and the project's canonical claims. Needs no license.
   * - ``minimal``
     - Yes
     - The default. Adds validation of all resources against the FHIR standard and their profiles,
       and checks ``package.json``.
   * - ``recommended``
     - Yes
     - ``minimal`` plus snapshot, id, naming and uniqueness rules. What Firely advises for an IG.
   * - ``<your series>``
     - Depends
     - Validates only the paths its own ``validate`` action lists.

.. warning::
   Running ``fhir check free`` in CI to avoid the license requirement means your resources are **not
   being validated**. Use ``minimal`` or better for a validation gate.

A series is a **name, not a path**. Firely Terminal looks for ``<series>.rules.yaml`` in the project
root, so ``fhir check myrules`` runs ``myrules.rules.yaml``. This is the most common mistake when
moving a working local setup into a pipeline.

Simplifier credentials and license
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Quality Control is a licensed feature, so the pipeline has to log in before it can run ``fhir check``
with a validating series. Store the credentials as secrets or protected variables in your CI/CD
platform and never commit them:

.. code-block:: Bash

     > fhir login email=$SIMPLIFIER_USERNAME password=$SIMPLIFIER_PASSWORD

Note this is the Simplifier **email address**, not a username. See :ref:`quality_control` for what
the license covers.

Projects that use SUSHI
^^^^^^^^^^^^^^^^^^^^^^^

SUSHI keeps its dependencies in ``sushi-config.yaml`` and does not emit a root ``package.json``, so
Firely Terminal has nothing to restore. On GitHub the official action handles this for you (see
below). On any other platform, generate a ``package.json`` from the SUSHI config before the restore
step:

.. code-block:: yaml

    - script: |
        set -euo pipefail
        npm install -g fsh-sushi
        sushi build .
        python3 - <<'PY'
        import json, yaml
        c = yaml.safe_load(open('sushi-config.yaml'))
        deps = {k: (v if isinstance(v, str) else v.get('version'))
                for k, v in (c.get('dependencies') or {}).items()}
        fhir_version = c.get('fhirVersion', '4.0.1')
        fhir_versions = [fhir_version] if isinstance(fhir_version, str) else fhir_version
        # SUSHI adds the core package implicitly; the manifest check needs it listed
        core = {'4.0': 'hl7.fhir.r4.core', '4.3': 'hl7.fhir.r4b.core', '5.0': 'hl7.fhir.r5.core'}
        if fhir_versions[0][:3] in core:
            deps.setdefault(core[fhir_versions[0][:3]], fhir_versions[0])
        publisher = c.get('publisher') or {}
        author = publisher if isinstance(publisher, str) else publisher.get('name', '')
        json.dump({'name': c.get('id', 'temp.package'),
                   'version': str(c.get('version', '0.0.0')),
                   'author': author,
                   'fhirVersions': fhir_versions,
                   'dependencies': deps}, open('package.json', 'w'), indent=2)
        PY
      displayName: 'SUSHI build and package.json from sushi-config.yaml'

Two things to watch:

* ``sushi build`` writes to ``fsh-generated/resources/``, so your rule series' ``parse`` action has
  to include that path or it will validate nothing.
* ``sushi-config.yaml`` dependencies come in both short form (``hl7.fhir.us.core: 3.1.0``) and long
  form (with ``version:`` / ``uri:``); the snippet above handles both.
* The snippet takes the ``author`` from ``publisher`` and adds the FHIR core package, which the
  ``package.json`` checks in ``minimal`` require. Without a ``publisher`` in your SUSHI config, the
  check reports the missing author.

Failing the build
-----------------

.. important::
   ``fhir check`` **exits 0 even when it reports errors.** It prints ``FAIL:`` with the issue counts
   and still returns a success exit code. A non-zero exit code means the check could not run at all —
   no license, an unknown series, or not a project folder.

That is deliberate: a broken setup fails loudly instead of quietly reporting "no issues". But it
means ``fhir check`` on its own is not a gate. Add ``--fail-on error`` to turn error-level findings
into exit code 1:

.. code-block:: Bash

     > fhir check myrules                    #reports issues, always exits 0
     > fhir check myrules --fail-on error    #exits 1 when there are errors
     > fhir check myrules --fail-on warning  #exits 1 on warnings too

``--fail-on`` was added in Firely Terminal 4.0.0. The older ``--fail`` flag still works but is
deprecated: on ``fhir check`` it exits 1 on *any* issue, warnings and information included.

One flag is enough for most pipelines. If you also want a report or an artifact out of the run, add
``--output`` and see :ref:`the full example <full_validation_example>`.

.. _firely_terminal_pipeline_action:

Option 1: the Firely Terminal pipeline action (GitHub)
------------------------------------------------------

If you are on GitHub, start here. We maintain
`FirelyTeam/firely-terminal-pipeline <https://github.com/FirelyTeam/firely-terminal-pipeline>`_, a
composite action that wraps the whole sequence — dependency resolution, optional SUSHI build,
``fhir check --fail``, and optionally the official HL7 Java validator as a second opinion.

.. note::
   The action installs Firely Terminal 3.5.0 by default, which runs on .NET 8, hence
   ``dotnet-version: 8.0.x`` below. To run Firely Terminal 4.0.0, set ``FIRELY_TERMINAL_VERSION: 4.0.0``
   and ``dotnet-version: 10.0.x``, and leave ``FIRELY_TERMINAL_VALIDATOR_ENGINE`` unset or at
   ``firely``: 4.0.0 no longer has the ``netsdk`` validator.

   For a SUSHI project, also commit a complete ``package.json`` (see the prerequisites above) and
   leave ``SUSHI_USE_CONFIG_DEPENDENCIES`` false, so the action uses your file. The ``package.json``
   the action generates from ``sushi-config.yaml`` has no author, no FHIR core package and a name
   without a dot, so it fails the checks that ``minimal`` and ``recommended`` run in 4.0.0.

.. code-block:: yaml

    name: Firely Validation
    on:
      push:
        branches: [ main ]
      pull_request:
        branches: [ main ]
      workflow_dispatch:

    jobs:
      CI_FHIR_VALIDATION:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4

          - name: Setup .NET SDK
            uses: actions/setup-dotnet@v4
            with:
              dotnet-version: 8.0.x

          # Only needed when JAVA_VALIDATION_ENABLED is true
          - name: Setup Java JDK
            uses: actions/setup-java@v4
            with:
              distribution: 'microsoft'
              java-version: '21'

          - name: Firely.Terminal (GitHub Actions)
            uses: FirelyTeam/firely-terminal-pipeline@v0.8.17
            with:
              PATH_TO_CONFORMANCE_RESOURCES: Conformance-resources
              PATH_TO_EXAMPLES: Examples
              PATH_TO_QUALITY_CONTROL_RULES: myrules
              DOTNET_VALIDATION_ENABLED: true
              JAVA_VALIDATION_ENABLED: true
              SIMPLIFIER_USERNAME: ${{ secrets.SIMPLIFIER_USERNAME }}
              SIMPLIFIER_PASSWORD: ${{ secrets.SIMPLIFIER_PASSWORD }}

Worth knowing before you adopt it:

* It is a **composite action**, so your job installs the toolchain: ``actions/setup-dotnet`` always,
  and ``actions/setup-java`` when you enable the Java validator. The action fails fast if either is
  missing.
* **Pin an exact tag.** Releases are ``vX.Y.Z`` and there is no floating major tag to follow.
* It runs on Linux GitHub runners only. It cannot be consumed from Azure DevOps or GitLab — for those,
  use option 2.
* The signal is the job's pass/fail status plus the log. The action publishes no artifacts, no job
  summary and no pull request annotations. If you need those, use option 2.
* ``SUSHI_ENABLED`` and ``SUSHI_USE_CONFIG_DEPENDENCIES`` cover FSH projects, so you do not need the
  converter snippet above.

The full input list lives in the repository's ``action.yml``, which is the authoritative source — the
README's option table lags behind it.

Option 2: your own pipeline (any platform)
------------------------------------------

Every platform boils down to the same steps: install the .NET SDK, install Firely Terminal, log in,
restore, check. Rolling it yourself is the way to go when you are not on GitHub, or when you want
control over reporting.

.. warning::
   Unlike the pipeline action above, the examples in this section are **not maintained or tested by
   Firely**. They are working starting points meant as inspiration — expect to adapt them to your
   repository layout, your rule series and your platform, and to test them before you rely on them
   as a gate.

   Firely supports Firely Terminal, not your CI/CD platform. For the syntax, the runner images,
   the secret handling and everything else around the ``fhir`` commands, follow your platform's own
   documentation:
   `GitHub Actions <https://docs.github.com/actions>`_,
   `Azure Pipelines <https://learn.microsoft.com/azure/devops/pipelines>`_,
   `GitLab CI/CD <https://docs.gitlab.com/ee/ci/>`_.

The smallest pipeline that gates
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

**GitHub Actions** — ``.github/workflows/validate.yml``:

.. code-block:: yaml

    name: FHIR Validation
    on:
      push:
        branches: [ main ]
      pull_request:
        branches: [ main ]

    jobs:
      validate:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4

          - uses: actions/setup-dotnet@v4
            with:
              dotnet-version: 10.0.x

          - name: Install Firely Terminal
            run: |
              dotnet tool install --global Firely.Terminal --version 4.0.0
              fhir -v

          - name: Validate
            env:
              SIMPLIFIER_USERNAME: ${{ secrets.SIMPLIFIER_USERNAME }}
              SIMPLIFIER_PASSWORD: ${{ secrets.SIMPLIFIER_PASSWORD }}
            run: |
              set -euo pipefail
              fhir login email=$SIMPLIFIER_USERNAME password=$SIMPLIFIER_PASSWORD
              fhir restore
              fhir check myrules --fail-on error

**Azure DevOps** — one pipeline definition, same sequence:

.. code-block:: yaml

    trigger:
      branches:
        include: [ main ]
    pr:
      branches:
        include: [ main ]

    pool:
      vmImage: ubuntu-latest

    steps:
      - task: UseDotNet@2
        displayName: Setup .NET SDK
        inputs:
          version: 10.0.x

      - script: |
          set -euo pipefail
          dotnet tool install --global Firely.Terminal --version 4.0.0
          fhir -v
        displayName: Install Firely Terminal

      - script: |
          set -euo pipefail
          fhir login email=$SIMPLIFIER_USERNAME password=$SIMPLIFIER_PASSWORD
          fhir restore
          fhir check myrules --fail-on error
        displayName: Validate
        env:
          SIMPLIFIER_USERNAME: $(SIMPLIFIER_USERNAME)
          SIMPLIFIER_PASSWORD: $(SIMPLIFIER_PASSWORD)

**GitLab CI** — ``.gitlab-ci.yml``, same sequence again. GitLab has no .NET setup task, so run the
job in the .NET SDK image and put the global tools folder on the ``PATH`` yourself:

.. code-block:: yaml

    validate:
      image: mcr.microsoft.com/dotnet/sdk:10.0
      rules:
        - if: $CI_COMMIT_BRANCH == "main"
        - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      before_script:
        - dotnet tool install --global Firely.Terminal --version 4.0.0
        - export PATH="$PATH:$HOME/.dotnet/tools"
        - fhir -v
      script:
        - fhir login email=$SIMPLIFIER_USERNAME password=$SIMPLIFIER_PASSWORD
        - fhir restore
        - fhir check myrules --fail-on error

``dotnet tool install --global`` puts ``fhir`` in ``$HOME/.dotnet/tools``, which is not on the
``PATH`` inside the SDK container — without that ``export`` the job dies on
``fhir: command not found``. There is no ``set -euo pipefail`` here because GitLab already stops the
job on the first failing ``script`` line.

Define ``SIMPLIFIER_USERNAME`` and ``SIMPLIFIER_PASSWORD`` as GitHub repository secrets, as
**secret** Azure pipeline variables, or as GitLab CI/CD variables
(**Settings > CI/CD > Variables**).

.. warning::
   A validating series needs a license, so this job holds credentials — and it runs on merge
   requests, where the branch being validated can change ``.gitlab-ci.yml`` itself. Marking the
   GitLab variable *Masked* does not help: masking only redacts the job log, it does not stop a job
   from writing the value somewhere else. Anyone who can push a branch can read it.

   GitLab's *Protected* flag is the real control, but it withholds the variable from pipelines on
   unprotected branches, which is exactly where merge requests run. So pick one:

   * **Use a dedicated Simplifier CI account** whose only purpose is running quality control, and
     leave the variable unprotected so merge requests can validate. Everyone with push access can
     still read those credentials — the point is that they are worth little on their own.
   * **Protect the credentials instead.** Mark the variable *Protected* and drop the
     ``$CI_PIPELINE_SOURCE == "merge_request_event"`` rule, so licensed validation runs only on
     protected branches. Merge requests then get no validation, or only ``fhir check free``, which
     :ref:`does not validate <quality_control>`.

   The same trade-off exists on GitHub and Azure DevOps — secrets are available to branch pull
   requests from the same repository — GitLab just makes the choice explicit. Only pull requests
   from forks are excluded by default on all three.

.. _full_validation_example:

A full example with a report and an artifact
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The lean version tells you the build failed; you then read the log to find out why. This version
also saves the results to a file, turns them into a markdown report attached to the run summary, and
publishes the file as an artifact — which is what you want when the pipeline runs on pull requests,
or when someone else has to act on the findings.

From Firely Terminal 4.0.0, ``fhir check --output qc.json`` saves the results as a Bundle with one
OperationOutcome per file (see :ref:`quality_control`). Every issue in it carries its file,
severity, code, location and message, so a report is a matter of reading JSON — no parsing of
console output. The file is written even when ``--fail-on`` makes ``fhir check`` exit 1, so the check
step stays the gate and the report steps only report.

.. note::
   Pipelines written for earlier versions often ran ``fhir check --push``, then ``fhir save``, and
   wrapped the result into a Bundle with ``jq``. ``--output`` replaces all three.

It works like this:

#. Install the .NET SDK and Firely Terminal, pinned to a version.
#. Log in to Simplifier.
#. Fail early if ``package.json`` is missing, then ``fhir config regenerate on`` and ``fhir restore``.
   ``regenerate on`` forces snapshots to be rebuilt from the differentials instead of trusting
   snapshots committed to the repository, so CI validates what your differentials actually say.
#. Run ``fhir check <series> --fail-on error --output <file>``. This step is the gate. Write the file
   outside the repository checkout, or the next ``fhir check`` reads it as part of your project.
#. Turn the Bundle into a markdown report — issue counts per file, then every issue — and attach it
   to the run summary.
#. Publish the Bundle as an artifact, for anyone who wants the raw results or a tool of their own.

The last two steps run unconditionally, so they also run on the failing builds that need them most.

Both pipelines below call the same report script. Save it in your repository as
``scripts/qc-report.py``:

.. code-block:: python

    import collections, json, sys

    # fhir check --output writes a Bundle with one OperationOutcome per file. The file name is in the
    # operationoutcome-file extension; issues for the whole project have no file.
    FILE = 'http://hl7.org/fhir/StructureDefinition/operationoutcome-file'
    ORDER = ['fatal', 'error', 'warning', 'information']

    issues = []
    for entry in json.load(open(sys.argv[1], encoding='utf-8')).get('entry', []):
        oo = entry['resource']
        file = next((x['valueString'] for x in oo.get('extension', []) if x['url'] == FILE), '(project)')
        for i in oo.get('issue', []):
            details = i.get('details', {})
            issues.append({'file': file, 'sev': i['severity'], 'msg': details.get('text', ''),
                           'code': ', '.join(c.get('code', '') for c in details.get('coding', [])),
                           'loc': ', '.join(i.get('expression', [])) or '-'})

    cell = lambda s: s.replace('|', r'\|')
    by_sev = collections.Counter(i['sev'] for i in issues)
    out = ['# FHIR Validation Report', '']
    if not issues:
        out.append('No validation issues found.')
    else:
        files = collections.Counter(i['file'] for i in issues)
        out += ['**%s** in %d file(s).' % (', '.join('%d %s' % (by_sev[s], s) for s in ORDER if by_sev[s]),
                                           len(files)), '',
                '| File | Errors | Warnings | Info |', '|---|--:|--:|--:|']
        for f, _ in files.most_common():
            c = collections.Counter(i['sev'] for i in issues if i['file'] == f)
            out.append('| `%s` | %d | %d | %d |' % (f, c['fatal'] + c['error'], c['warning'], c['information']))
        out += ['', '## Issues', '', '| Severity | File | Code | Location | Message |', '|---|---|---|---|---|']
        for i in sorted(issues, key=lambda i: (ORDER.index(i['sev']), i['file'])):
            out.append('| %s | `%s` | `%s` | `%s` | %s |' % (i['sev'], i['file'], i['code'], i['loc'], cell(i['msg'])))

    report = '\n'.join(out) + '\n'
    open('validation-report.md', 'w', encoding='utf-8').write(report)
    print(report)

The report groups issues by file, because the Bundle names the file but not the rule that raised
the issue. The code in ``issue.details.coding`` tells you what kind of issue it is.

**Azure DevOps:**

.. code-block:: yaml

    # Firely Terminal FHIR resource validation.
    # Requires a package.json in the repo root and scripts/qc-report.py. Define SIMPLIFIER_USERNAME
    # and SIMPLIFIER_PASSWORD as *secret* pipeline variables, or in a linked variable group.

    trigger:
      branches:
        include: [ main, develop, release/* ]
    pr:
      branches:
        include: [ main ]

    pool:
      vmImage: ubuntu-latest

    variables:
      FIRELY_TERMINAL_VERSION: 4.0.0
      # Rule series name = the "<series>.rules.yaml" filename prefix, not a path.
      QC_RULE_SERIES: myrules
      # Outside the checkout, or the next fhir check reads it as part of the project.
      QC_OUTPUT: $(Build.ArtifactStagingDirectory)/qc.json

    steps:
      - task: UseDotNet@2
        displayName: Setup .NET SDK
        inputs:
          version: 10.0.x

      - script: |
          set -euo pipefail
          dotnet tool install --global Firely.Terminal --version $(FIRELY_TERMINAL_VERSION)
          fhir -v
        displayName: Install Firely Terminal

      - script: fhir login email=$SIMPLIFIER_USERNAME password=$SIMPLIFIER_PASSWORD
        displayName: Simplifier login
        env:
          SIMPLIFIER_USERNAME: $(SIMPLIFIER_USERNAME)
          SIMPLIFIER_PASSWORD: $(SIMPLIFIER_PASSWORD)

      - script: |
          set -euo pipefail
          if [ ! -f package.json ]; then
            echo "package.json not found in the repo root. Firely Terminal needs it to resolve dependencies."
            exit 1
          fi
          fhir config regenerate on
          fhir restore
        displayName: FHIR dependency restore

      - script: fhir check $(QC_RULE_SERIES) --fail-on error --output "$(QC_OUTPUT)"
        displayName: Run quality control checks
        # The gate: exits 1 on errors, and still writes the Bundle for the steps below.

      - script: |
          set -euo pipefail
          python3 scripts/qc-report.py "$(QC_OUTPUT)"
          echo "##vso[task.uploadsummary]$(System.DefaultWorkingDirectory)/validation-report.md"
        displayName: Attach report to build summary
        condition: succeededOrFailed()

      - task: PublishPipelineArtifact@1
        displayName: Publish validation results
        condition: succeededOrFailed()
        inputs:
          targetPath: $(QC_OUTPUT)
          artifact: fhir-validation-results

**GitHub Actions** — the same pipeline. Only the plumbing differs: ``$RUNNER_TEMP`` instead of
``Build.ArtifactStagingDirectory``, ``$GITHUB_STEP_SUMMARY`` instead of ``task.uploadsummary``,
``actions/upload-artifact`` instead of ``PublishPipelineArtifact@1``, and ``if: always()`` instead of
``condition: succeededOrFailed()``.

.. code-block:: yaml

    name: FHIR Validation
    on:
      push:
        branches: [ main, develop, 'release/*' ]
      pull_request:
        branches: [ main ]
      workflow_dispatch:

    env:
      FIRELY_TERMINAL_VERSION: 4.0.0
      # Rule series name = the "<series>.rules.yaml" filename prefix, not a path.
      QC_RULE_SERIES: myrules

    jobs:
      validate:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4

          - name: Setup .NET SDK
            uses: actions/setup-dotnet@v4
            with:
              dotnet-version: 10.0.x

          - name: Install Firely Terminal
            run: |
              set -euo pipefail
              dotnet tool install --global Firely.Terminal --version "$FIRELY_TERMINAL_VERSION"
              fhir -v

          - name: Simplifier login
            env:
              SIMPLIFIER_USERNAME: ${{ secrets.SIMPLIFIER_USERNAME }}
              SIMPLIFIER_PASSWORD: ${{ secrets.SIMPLIFIER_PASSWORD }}
            run: fhir login email=$SIMPLIFIER_USERNAME password=$SIMPLIFIER_PASSWORD

          - name: FHIR dependency restore
            run: |
              set -euo pipefail
              if [ ! -f package.json ]; then
                echo "package.json not found in the repo root. Firely Terminal needs it to resolve dependencies."
                exit 1
              fi
              fhir config regenerate on
              fhir restore

          - name: Run quality control checks
            # The gate: exits 1 on errors, and still writes the Bundle for the steps below.
            # RUNNER_TEMP is outside the checkout, so the next fhir check does not read the file.
            run: fhir check "$QC_RULE_SERIES" --fail-on error --output "$RUNNER_TEMP/qc.json"

          - name: Attach report to run summary
            if: always()
            run: |
              set -euo pipefail
              python3 scripts/qc-report.py "$RUNNER_TEMP/qc.json"
              cat validation-report.md >> "$GITHUB_STEP_SUMMARY"

          - name: Publish validation results
            if: always()
            uses: actions/upload-artifact@v4
            with:
              name: fhir-validation-results
              path: ${{ runner.temp }}/qc.json

Running the same checks locally
-------------------------------

The pipeline runs nothing you cannot run yourself. From your project folder:

.. code-block:: Bash

     > fhir login email=<your email> password=<your password>
     > fhir restore
     > fhir check myrules --fail-on error --output ../qc.json   #the same check, exit code and Bundle
     > python scripts/qc-report.py ../qc.json                   #the same report, in validation-report.md

The ``../`` keeps the Bundle outside your project folder, as in the pipeline. Run ``fhir restore``
again only when ``package.json`` changes.

Adapting the examples
---------------------

* **Report without gating.** Drop ``--fail-on error`` from the check step. The report is still
  attached to the run, but findings no longer fail the build.
* **Treat warnings as errors.** Use ``--fail-on warning`` instead.
* **XML instead of JSON.** ``--output qc.xml`` writes the same Bundle as XML. The report script reads
  JSON only.
* **Other platforms.** Jenkins, Bitbucket Pipelines and the rest need the same three
  things: a .NET SDK, ``dotnet tool install --global Firely.Terminal``, and the ``fhir`` commands
  above. Only the secret handling and the report plumbing are platform-specific.
* **Runner requirements.** The examples use ``set -euo pipefail`` and ``python3``, so they
  assume a Linux agent. ``ubuntu-latest`` on both GitHub and Azure DevOps has both; the
  ``dotnet/sdk`` container GitLab runs on does not ship ``python3``, so install it in the job (or
  use a GitLab-hosted runner image that has it) before reusing the report step there.
* **A second opinion.** To also run the official HL7 Java validator, the
  :ref:`pipeline action <firely_terminal_pipeline_action>` does it with one input on GitHub;
  elsewhere, download ``validator_cli.jar`` and add a step of your own.

See :ref:`automating_simplifier_sync` for other things worth automating with Firely Terminal, such
as keeping a Simplifier project in sync with your repository.
