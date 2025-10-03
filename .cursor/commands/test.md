Please write comprehensive test suite for this feature we have developed.
Start with unit tests.
Write integration tests too.

objectives
	1.	write thorough unit tests first
	2.	then add integration tests that exercise realistic cross-module flows
	3.	maximize meaningful coverage, not just line coverage
	4.	avoid flaky tests, external network calls, and hidden global state
	5.	document rationale, fixtures, and edge cases

constraints
	•	tests must be deterministic; seed all randomness
	•	no live network or external api calls; use mocks, stubs, or local test doubles
	•	keep individual tests under 200 ms where feasible
	•	adhere to repo conventions for structure, naming, and style
	•	prefer small, focused tests; 1 assertion theme per test
	•	ensure tests are idempotent and parallel-safe
	•	include both positive and negative cases
	•	include property-based tests where suitable
	•	check i18n, unicode, and timezone handling if relevant

test design checklist
	•	happy path
	•	boundary values
	•	invalid inputs and schema violations
	•	concurrency/race conditions if applicable
	•	retries, timeouts, backoff behavior
	•	caching semantics and cache invalidation
	•	idempotency of critical operations
	•	pagination, sorting, filtering
	•	security: authn/authz decisions, input validation, output encoding
	•	errors: exceptions mapped to user-facing responses
	•	resource cleanup: files, sockets, db handles
	•	localization: non-ascii, rtl text, mixed locales
	•	time: tz, dst transitions, leap seconds where relevant
	•	persistence: transactionality and rollback behavior