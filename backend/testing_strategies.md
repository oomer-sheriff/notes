# Backend Testing Strategies

Reliable backends rely on automated tests.

## 1. The Testing Pyramid
*   **Unit Tests (70%)**: Test single function/class in isolation. Fast (ms).
*   **Integration Tests (20%)**: Test interaction between components (API -> DB). Slower (seconds).
*   **E2E Tests (10%)**: Test full flow (Browser -> API -> DB). Slowest (minutes).

## 2. Tools (Python)

### Pytest
The standard framework.
*   **Fixtures**: Setup/Teardown logic (e.g., create a temp DB, insert test user).
    ```python
    @pytest.fixture
    def test_db():
        db = create_db()
        yield db
        db.drop()
    ```
*   **Parametrization**: Run same test with different inputs.
    ```python
    @pytest.mark.parametrize("input,expected", [(1, 2), (2, 3)])
    def test_increment(input, expected):
        assert increment(input) == expected
    ```

### Mocking (unittest.mock)
Faking external dependencies.
*   **Why**: You don't want your Unit Test to actually charge a Credit Card or email a user.
*   **How**:
    ```python
    from unittest.mock import patch

    # Replace 'stripe.Charge.create' with a fake function
    @patch('stripe.Charge.create')
    def test_payment(mock_stripe):
        mock_stripe.return_value = {"status": "success"}
        result = process_payment(100)
        assert result == "Paid"
    ```

## 3. Dealing with Databases
*   **In-Memory (SQLite)**: Fast, but might behave differently than Postgres (jsonb, arrays).
*   **Test Containers (Docker)**: Spin up a real Postgres Docker container for tests. Best practice for Integration Tests.

## 4. TDD (Test Driven Development)
*   **Red**: Write a failing test.
*   **Green**: Write just enough code to pass.
*   **Refactor**: Clean up the code while keeping tests green.

## Glossary

*   **E2E (End-to-End) Tests**: Tests that simulate a real user scenario from start to finish (e.g., controlling a browser) to verify the entire system works together.
*   **Fixture**: A fixed state of a set of objects used as a baseline for running tests (e.g., a test database with known data).
*   **Integration Tests**: Tests that verify different modules or services work correctly when combined (e.g., API server talking to Database).
*   **Mocking**: Replacing a real object (like a payment gateway) with a simulated implementation to isolate the unit being tested.
*   **TDD (Test Driven Development)**: A software development process where you write a failing test before writing the code to make it pass.
*   **Unit Tests**: Tests that verify the behavior of a small, isolated piece of code (like a single function) without external dependencies.
