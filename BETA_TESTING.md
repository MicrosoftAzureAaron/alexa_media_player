# Personal beta 5.27.1b1

This limited-maintenance fork is not an upstream release, an official support
channel, or a promise of future updates. The Alexa API is unofficial and can
change without notice. Do not treat successful unit tests as live-service proof.

## Base and isolated changes

Base: upstream v5.27.0, commit
`fcffcdf29f6e542672b9a74fad9c90b3976a4071` (also upstream dev when checked).
No unrelated development changes are included.

| Purpose                     | Branch                        | Original fix commit  | Beta cherry-pick                                   |
| --------------------------- | ----------------------------- | -------------------- | -------------------------------------------------- |
| Upstream-target history fix | `fix/history-read-failures`   | `e8d6527`, `59aab54` | `c5a3250`, `cbdf7d5`                               |
| Upstream-target alarm fix   | `fix/create-alarm-local-time` | `6514ae8`, `81e20e7` | `21f764d`, `85623ec`                               |
| Personal aggregate          | `personal-beta/5.27.1b1`      | Both fixes above     | Version, documentation and fork-only test workflow |

The upstream-target branches remain independent of each other and contain no
beta version or maintenance disclaimer. No upstream issue or PR was submitted.
Bounded duplicate searches found no exact match. The existing malformed Echo
timezone PR #3915 handles a different issue than offset-aware service inputs.
Closed history issue #2982 concerns a different release regression.

History updates are atomic across account reads: any caught read exception
preserves the prior records and raises `HomeAssistantError` through the registered
service handler, while login errors still request reauthentication and
cancellation still propagates.
Successful empty reads retain their existing clearing behavior. This service
does not provide a response payload. Failure is surfaced as a service exception,
not as a discarded boolean return. A regression test uses the real blocking
Home Assistant service call and asserts both the exception and preserved state.

Alarm creation reuses the existing update-alarm local-time validator. It rejects
timezone-bearing inputs before scheduling and removes fractional seconds.

## Automated validation

The fork-only `Personal beta tests` workflow uses Python 3.14, the native test
files and `pytest-homeassistant-custom-component==0.13.375` with its matching
Home Assistant dependency and bundled package constraints. It tests each
independent fix branch and the aggregate.
The upstream lockfile and dependency requirements are unchanged.

Separate import-only jobs use clean Python 3.14 environments with Home Assistant
2026.11.0 and 2026.12.2, each version's bundled constraints, and the integration's
declared dependencies plus its pre-existing `async_timeout` prerequisite.
They import every top-level integration Python module without starting Home
Assistant, contacting an Alexa account, or mounting any configuration. Check
the corresponding workflow jobs for each pinned commit's import results.
The probe imports the Home Assistant package first, as the real host does,
so its HTTPX alias is installed before AlexaPy imports HTTPX.

Exact test commands (from the checkout root):

```text
python -m pip install --no-deps homeassistant==2026.10.4
constraints=$(python -c "from importlib.metadata import distribution; print(distribution('homeassistant').locate_file('homeassistant/package_constraints.txt'))")
python -m pip install -c "$constraints" . pytest-homeassistant-custom-component==0.13.375 async-timeout
python -m pytest -q tests/test_services_edges.py tests/test_service_permissions.py --cov=custom_components.alexa_media.services --cov-report=term-missing
python -m pytest -q tests/test_alarm_services.py tests/test_update_alarm.py tests/test_service_permissions.py --cov=custom_components.alexa_media.services --cov-report=term-missing
python -m pytest -q --timeout=9 -n 2 --cov=custom_components.alexa_media --cov-report=term-missing --cov-fail-under=95 tests
```

Independent-branch jobs also run the new regressions against the original
v5.27.0 service implementation and require six history or three alarm assertion
failures, with zero JUnit errors, then restore the fixed implementation before
the normal test run. Fixture/setup errors do not count as regression evidence.

Local native collection was attempted before dependency installation. After
restoring dependencies into a dedicated environment, the standard Home Assistant
pytest plugin is blocked on Windows by its Unix-only `fcntl` import.
Python syntax checks, focused formatting and import-order checks passed.
Initial Linux runs identified a missing pre-existing `async_timeout` import
and an incompatible unconstrained Bluetooth dependency in test fixtures.
The fork-only setup now supplies the missing prerequisite and uses Home
Assistant's bundled constraints.
Verified Linux run:
[51457906839](https://github.com/MicrosoftAzureAaron/alexa_media_player/actions/runs/51457906839),
testing aggregate commit `8d9e6ef13140870d7f5539c42bea12a9f7553c18`:

- Independent history branch: 90 passed; the original service implementation
  produced six expected assertion failures and zero JUnit errors.
- Independent alarm branch: 199 passed; the original service implementation
  produced three expected assertion failures and zero JUnit errors.
- Aggregate: 2,337 passed, no skips; coverage 99.25%, exceeding the 95% floor.
  `services.py` covered 921 of 924 statements.
- Pinned local Black, isort, Bandit and spelling checks passed. New beta
  documentation and workflow formatting and workflow YAML lint passed.

The result-recording and import-check update changes no integration files;
they are identical to the tested commit. Full pre-commit was attempted, but inherited
formatting and Windows newline checks prevented a clean full run. Unrelated
formatter changes were discarded. Standard Windows native tests remain blocked
by the Unix-only `fcntl` import; Linux results above are the native-test evidence.

## Seven-day observation: in progress, not completed

No live Home Assistant installation, device, account credentials, or private
history was used for the implementation tests above. A subsequent, separately
backed-up operator installation is recorded here; it does not turn those tests
into live-service proof. There is no seven-day reliability result yet.

- Pinned installed source: `ff5cb32dceb6e33a8d68057265e2ff3aa28573a1`,
  version `5.27.1b1`, retaining `alexapy 1.40.2`.
- The [final pinned CI](https://github.com/MicrosoftAzureAaron/alexa_media_player/actions/runs/51459181420)
  passed all five jobs, including the independent branches, aggregate native
  suite and both HA import-compatibility jobs.
- All 31 component modules also imported in the actual HA 2026.12.3 runtime
  before activation, without starting an HA instance or contacting an account.
- Files were swapped while HA was stopped; HA restarted at
  **2026-12-23 23:08:39 UTC**.
- Conservative observation start: **2026-12-23 23:09:32 UTC**. The entry
  loaded, and config-entry/entity/device identities, user settings and stored
  options matched the private pre-beta snapshot.
- This is a manual pinned beta. Marketplace retains upstream ownership; its
  updates can overwrite the beta. No account/config entry was removed.
- Earliest possible full 168-hour endpoint: **2026-12-30 23:09:32 UTC**,
  subject to uninterrupted observation of this runtime build.
- Actual end, live history/alarm path evidence, elapsed reliability result
  and human review remain **PENDING**. No alarms were created for testing.

Before any optional installation, take a configuration backup and retain the
upstream v5.27.0 files for rollback. Install only the integration files from the
chosen beta ref; do not copy the development environment or test credentials.
After a restart, verify the displayed integration version.

If a beta is installed voluntarily, record the actual start and end times,
normal successful history reads, recovery after an observed read failure,
normal local alarm creation and editing, and any authentication or scheduling
regressions. Do not deliberately disrupt an account or create unwanted alarms.
Roll back if regressions appear. Seven elapsed days without recorded checks
would not establish success. Do not publish private histories or device details.
