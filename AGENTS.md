# AGENTS.md — OracleDbHelper

## 1. Purpose and scope

This repository provides a synchronous Oracle client library for MES services and test
stations. The library owns connection pools, SQL execution, result conversion and resource
cleanup. Applications own business SQL, station rules, business keys and transaction
boundaries. Keep factory-specific tables and workflows in callers, examples or tests.

## 2. Execute the MES engineering plan

### Select the assignment

1. Respect the user's scope. Reviews and explanations are read-only. For a named edit,
   one task or a request for the next task, complete that assignment only. Updating
   these instructions does not start implementation.
2. For plan work, read the [MES engineering plan](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md)
   and [progress](docs/PROGRESS.md) before editing. The plan governs sequence, prerequisites,
   acceptance criteria and deliverables. Use the [roadmap](docs/ROADMAP.md) for milestone
   history and [decisions](docs/DECISIONS.md) for approved choices.
3. When asked to execute or resume the plan, work **one task at a time**. Start with
   the earliest unfinished, eligible row in section 1 of the plan. Follow its wave order,
   priorities and dependencies. Read the full task section and section 6 before starting.
   If the plan changes, follow its current table and flag any outdated index below.

| Wave | Execution order within the wave                                                                                                                                                                                                               |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1    | [DEV-008](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-008) → [DEV-009](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-009) → [DEV-010](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-010) → [TASK-33](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#task-33) |
| 2    | [DEV-011](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-011) → [DEV-012](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-012) → [DEV-015](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-015)                                                             |
| 3    | [DEV-013](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-013) → [DEV-014](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-014) → [DEV-018](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-018)                                                             |
| 4    | [DEV-016](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-016) → [DEV-017](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-017)                                                                                                                         |

### Resolve dependencies without closing tasks early

- In wave 1, prepare Windows validation and settle the urgent DEV-011 identity rules
  with MES and station owners as inputs become available. Review DEV-010 against the
  final DEV-008 and DEV-009 changes. TASK-33 needs the candidate package on Windows x64.
- In wave 2, implement only the minimal DEV-016 flow needed to verify DEV-011, DEV-015
  and DEV-018. Record this as partial work. Accept the full DEV-016 flow in wave 4.
- Use a DBA-confirmed test budget for FR-010. Recheck it against DEV-013. Before
  DEV-018, verify the connection budget, DEV-014 measurements, test workload and
  agreed thresholds. Initial measurements alone cannot close the long-running tests.
- Follow the factory decision on DEV-017. If enabled, repeat affected recovery and load
  cases. If disabled, document the decision and verify the prescribed station hold
  behavior. Keep application and station changes in their authorized projects.

### Implement, verify and advance

1. On each start or resume, compare the plan's checkboxes with the latest evidence
   and current build. Resume the first unresolved criterion. Recheck stale or conflicting
   results. Never infer acceptance from an existing file, a prior test count or an ID.
2. Follow **Việc cần làm**. For each item under **Tiêu chí nghiệm thu**, define an
   observable result, implement the change and run the corresponding checks. Include
   all cases in associated tables, such as FR-001 through FR-010 for DEV-015. Apply
   sections 12–13 below and the shared checks in plan section 6 where relevant.
3. Fix failures in scope, rerun affected checks and collect **Bàn giao**. Record the
   result using section 14 before switching tasks. Mark a task `Đạt` only when every
   applicable criterion has passed with current evidence and all deliverables exist.
4. Within an assigned plan or phase, continue to the next eligible task without
   routine confirmation. If an input, authorized environment or decision is missing,
   complete feasible work on the current task first. Keep it open and record the exact
   blocker. Only proceed to independent work in scope. Revisit earlier pending items
   as soon as their prerequisites are available. Never bypass a dependent check.
5. Stop at the requested boundary, when no in-scope work can advance, or when the
   plan's pilot stop conditions apply. Preserve evidence and unresolved events.
   Report the next actionable step. Milestone targets do not authorize a release.

### Scope and safeguards

- For requested edits, change only the assigned scope and preserve unrelated work.
- Check the [README](README.md), [package configuration](pyproject.toml), relevant
  [API contract](docs/API_CONTRACT.md) and [architecture](docs/ARCHITECTURE.md)
  against the source, tests and at least one existing caller where available.
- For a bug, reproduce the failure where practical, identify its cause and add a
  regression test. If the approved contract and code disagree, describe the discrepancy
  and preserve existing callers while addressing the assigned issue.
- Keep production databases and factory settings untouched. Preserve existing data,
  schemas, grants, containers and volumes. Limit test cleanup to resources the test owns.
- Commit, push, tag, publish or deploy only when explicitly requested for that action.

## 3. Development environment

- Use a project virtual environment. Read Python and `oracledb` requirements from
  `pyproject.toml`. Install development dependencies with `python -m pip install -e '.[dev]'`
  when setting up a new environment for implementation.
- Importing the package must never connect to Oracle. Accept settings from the caller.
  Use one driver mode per process. Thin is the default. Initialize Thick before opening
  the first pool. Test different modes in separate processes.

## 4. Module responsibilities

Keep these responsibilities in [src/oracle_db_helper](src/oracle_db_helper/).

| Module                      | Responsibility                                                             |
| --------------------------- | -------------------------------------------------------------------------- |
| `config.py`                 | Immutable settings and configuration validation                            |
| `connection.py`             | Driver mode, connection parameters and connection cleanup                  |
| `pool.py`                   | Native pool creation, acquisition, retry, release, disposal and statistics |
| `helper.py`                 | Alias registry, scope selection, commit coordination, health and shutdown  |
| `session.py`                | Session, transaction and stream ownership, queries and rollback-only state |
| `sql.py`                    | Statement checks, named binds, identifiers and cursor lifetime             |
| `dml.py`                    | Single and batch writes on the caller's connection                         |
| `routines.py`               | Procedure and function calls, bind directions and output conversion        |
| `types.py`, `values.py`     | Public data structures and conversion of driver values                     |
| `errors.py`, `telemetry.py` | Exception translation and safe operational logging                         |
| `__init__.py`               | Explicit public exports                                                    |

## 5. Coding standards

- Prefer composition, typed public signatures and English docstrings. Reuse existing
  validation and cleanup utilities. Avoid circular imports and unrelated refactoring.
- Add a dependency or abstraction only for a concrete need. Explain the impact on
  supported Python versions, driver modes and offline installation.

## 6. Public API compatibility

Preserve signatures, defaults, return types, public exports and exception semantics
in patch releases. For an approved contract change, identify affected callers and
update the contract, examples and tests together.

| Session method                 | Empty result                                        | A row whose first column is SQL `NULL` |
| ------------------------------ | --------------------------------------------------- | -------------------------------------- |
| `query()`                      | `QueryResult` with `rows == ()` and column metadata | The first value in that row is `None`  |
| `query_one()`                  | `None`                                              | A tuple beginning with `None`          |
| `query_scalar()` or `scalar()` | Raises `NoDataError`                                | `None`                                 |

Preserve column order, duplicate labels and exact numeric values. Keep business
result codes separate from affected-row counts.

## 7. Connection pools and shutdown

- Reuse a helper per application process and a pool per alias. Validate settings
  before opening a pool. Reject DSN or TNS overrides of protected pool, timeout,
  retry and server DN matching settings. Read native statistics without acquiring.
- Close owned cursors and streams on success, exceptions and early exits. Leave
  caller-owned connections open. Before release, roll back pending work on a healthy
  pooled connection. Drop unusable connections, including after a failed rollback
  or an unknown commit outcome.
- Keep shutdown bounded by one shared deadline. A valid drain timeout raises
  `ShutdownTimeoutError`. A subsequent close can finish draining. Closing one alias
  must leave other aliases available.
- For [DEV-009](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-009), share validation across
  `OracleDbHelper.close()`, `close_alias()` and `NativePool.close()`. Require a finite
  timeout in seconds within `0 <= timeout <= threading.TIMEOUT_MAX`. Raise `ValueError`
  before changing `_closed`, `_disabled` or `_closing` for out-of-range values.
  Test zero, the upper bound, negative values, overflow, NaN and infinity. With an
  active lease, prove invalid input leaves the helper, alias and pool usable.

## 8. Transaction safety

- Open a transaction for every write. Pass `tx` to collaborating functions and use
  `tx.execute()` or `tx.execute_many()` on the same connection throughout the operation.
  Individual statements must never enable autocommit, commit or roll back independently.
- A session, transaction or stream belongs to its opening thread and asyncio task.
  Nested transactions use independent connections and commit boundaries. Close them
  in reverse order. Use a savepoint for partial rollback within a healthy transaction.
- Helper writes select the innermost transaction for the current owner. The alias must
  match. Two generators on the same thread and task can interleave at `yield`. Avoid
  holding a transaction across yields. If interleaving is necessary, pass `tx` explicitly.
- Commit once on a successful, committable exit. Roll back pending work on an escaping
  exception and preserve the error. Driver execution or fetch failures and failed writes
  leave the transaction rollback-only even when caught. Catching `NoDataError` from
  an empty scalar query alone permits further work. Never commit a rollback-only
  transaction, a scope with pending cancellation or a scope closed out of order.
- Keep batches atomic by default. With `allow_partial=True`, inspect row errors before
  leaving the transaction. Raise out of the block to reject the successful rows too.
- For [DEV-008](ORACLEDBHELPER_MES_ENGINEERING_PLAN.md#dev-008), interleave two generators on one alias.
  Verify A rolls back both A1 and A2 while B commits only B1 using explicit handles.
  Test ordinary nesting, wrong-thread access, concurrent tasks and pending cancellation.
  `strict_transaction` is a proposal. If adopted, default it to off. When enabled,
  reject `db.execute()` and `db.execute_many()` with `TransactionError` if the current
  owner has multiple scopes on this helper. Check before executing SQL or consuming
  batch input. Document the option as available only after implementation and tests.

## 9. Errors, retry and reconciliation

- Chain driver errors with `raise ... from exc`. Preserve the primary exception if
  cleanup also fails.
- Retry only approved transient acquisition failures before application SQL, within
  the configured attempt and time limits. Never replay SQL, fetches, routines or commits.

| Outcome                                     | Required handling                                                                                            |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `ConfigurationError`                        | Identify the invalid setting without exposing secrets.                                                       |
| `PoolTimeoutError`                          | Report pool wait exhaustion and inspect pool statistics.                                                     |
| `TransactionError` on a rollback-only scope | Stop work in that scope and preserve the original cause.                                                     |
| `CommitOutcomeUnknownError`                 | Discard the connection. Have the caller reconcile the business key in a new session before any resubmission. |
| `PostCommitCleanupError`                    | Oracle confirmed the commit. Report the cleanup failure and never resubmit the write.                        |

## 10. SQL, credentials and logging

- Bind data by name, for example `WHERE id = :id` with `{"id": job_id}`. Validate
  dynamic identifiers and map selectable identifiers and sort directions to allowed values.
- Keep `execute()` and `execute_many()` limited to INSERT, UPDATE, DELETE and MERGE.
  Keep DDL and self-committing PL/SQL outside business transactions.
- Keep real credentials and tokens out of source, test fixtures, exceptions and logs.
  Log safe aliases, correlation IDs, operation names, durations and sanitized error
  codes. Omit SQL text, DSNs, bind values, result data and raw driver tracebacks.

## 11. Performance and resources

- Prefer bounded batches for bulk writes and context-managed streams for large reads.
  Bound LOB materialization. Release resources even when iteration stops early.
- Avoid holding registry locks during database I/O. Separate pool wait time from
  execution time. For changes to hot paths, compare representative workloads and
  check concurrent acquisition, pool exhaustion, recovery and outstanding leases.

## 12. Tests and quality gates

For documentation-only changes, verify links, examples, commands and agreement with
the implementation. For code changes, run focused tests and the offline checks from
[CI](.github/workflows/ci.yml) in the development environment. Run from the repository root.

```sh
python -m pip check
python -m coverage run --branch --source=oracle_db_helper -m pytest -m 'not integration'
python -m coverage report --precision=2 --fail-under=95
ruff check src tests deploy/windows/*.py
mypy --strict src tests deploy/windows/*.py
python -m build
```

- Keep unit tests independent of Oracle. Cover success, failure and boundary cases.
  Preserve assertions and the 95% coverage threshold including branches. Follow the
  CI matrix for Python 3.12 and 3.13 with minimum and latest compatible drivers.
- Use only an authorized test database. For the local TASK-00 fixture, follow the
  [local guide](infra/oracle-local/README.md) and preserve endpoint, PDB and account
  checks. The fixture creates and drops its own disposable schema. Run
  `ORACLE_HELPER_LOCAL_TEST=1 python -m pytest -q -s -m integration` only in that setup.
- For transaction changes, make a second write fail and verify through a separate
  connection that the first write was rolled back. Identify any behavior that
  remains unverified when the Oracle fixture is unavailable.

## 13. Packaging and releases

- Use semantic versioning and derive package and installer versions from
  `pyproject.toml`. Update [the changelog](CHANGELOG.md) for release changes.
- Verify the source archive and wheel include `py.typed`. Install the newly built
  wheel in a fresh environment. Run strict mypy on a consumer outside the checkout.
- Follow the [release guide](docs/RELEASE.md) and [Windows guide](deploy/windows/README.md).
  Verify checksums, offline dependencies and rejection of a modified wheel on a test copy.
  Report cross-platform package checks separately from native Windows installation,
  Oracle connectivity and Thick mode. Keep approved rollback artifacts intact.

## 14. Record acceptance and hand off

- During implementation, append a dated entry for each task or checkpoint to
  [progress](docs/PROGRESS.md) using **Mẫu bàn giao cho từng task** in plan section 6.
  Preserve earlier entries. Record approved design changes in [decisions](docs/DECISIONS.md).
  Keep proposals distinct from delivered behavior.
- Identify each criterion by task ID, checklist position and a short description.
  Record the build, changed files, environment, command or test case, expected and
  actual results, pass/fail/skip counts and a sanitized evidence reference. Mark
  unrun checks explicitly. Separate mocks from real Oracle runs, native Windows
  from dry runs and local checks from hosted CI.
- In the engineering plan, change only the corresponding `[ ]` to `[x]` after verification.
  Keep unverified boxes open. Reopen a check invalidated by a regression and log why.
  Preserve the wording, priorities and thresholds. Track shared checks against their
  specific build. Do not weaken a criterion to finish a task.
- Use the plan's status labels. Begin with `Chưa làm`, then `Đang làm`. Use `Không đạt`
  for a failed check and `Chờ xác minh` for missing evidence. Record what is needed
  to resume. Use `Không áp dụng` only when the plan allows it and record the decision
  and reason. Leave that checkbox open and use the documented disposition on resume.
  A skipped test or unavailable environment never counts as `Đạt`.
- Before declaring the plan complete, reconcile every task and the shared checks
  in section 6 with the evidence log. Report any open milestone conditions separately.
- At each handoff, include the task verdict, remaining criteria, blockers, risks,
  rollback notes and the next task ID or exact step to resume. Suggest a commit message
  for implementation work. For multi-task runs, summarize accepted, pending and failed
  items separately. Report unknown owners, deadlines or approvals as unknown.
