# e9571_http_pro_lib Usage Examples

This document demonstrates the usage of the `e9571_http_pro_lib` module in a Rust program, designed for casino-related HTTP operations such as sending JSON POST requests and making GET requests with custom headers.

## Source Code Example

Below is a Rust program showcasing HTTP functions from the `e9571_http_pro_lib` module. The code uses the `tokio` runtime for asynchronous operations, sends POST and GET requests, and handles responses with custom headers, leveraging `serde_json` for JSON data.

```rust
use e9571_http_pro_lib::e9571_http_pro_lib::{post_json, marmot_worker_post_json, create_url_data_get_header};
use serde_json::json;
use std::collections::HashMap;

#[tokio::main]
async fn main() -> Result<(), e9571_http_pro_lib::Error> {
    let url = "http://127.0.0.1:10011/process?id=1";

    // Example 1: POST JSON using post_json
    let post_data = json!({"id": 1, "action": "process"});
    println!("Testing post_json...");
    let post_response = post_json(url, &post_data).await?;
    println!("post_json Response: {}", post_response);

    // Example 2: POST JSON using marmot_worker_post_json with headers
    let mut headers = HashMap::new();
    headers.insert("Authorization".to_string(), "Bearer test_token".to_string());
    headers.insert("Content-Type".to_string(), "application/json".to_string());
    println!("Testing marmot_worker_post_json...");
    let (marmot_post_response, marmot_headers) = marmot_worker_post_json(url, Some(headers), &post_data).await?;
    println!("marmot_worker_post_json Response: {}\nHeaders: {}", marmot_post_response, marmot_headers);

    // Example 3: GET request with headers using create_url_data_get_header
    let mut get_headers = HashMap::new();
    get_headers.insert("Accept".to_string(), "application/json".to_string());
    println!("Testing create_url_data_get_header...");
    let (get_response, get_headers_json) = create_url_data_get_header(url, get_headers).await?;
    println!("create_url_data_get_header Response: {}\nHeaders: {}", get_response, get_headers_json);

    Ok(())
}
```

## Explanation of Functions

The `e9571_http_pro_lib` module provides utility functions for HTTP requests, ideal for casino applications to interact with APIs for betting, user management, or transaction processing.

1. **`post_json`**:
   - Sends a POST request with a JSON payload to the specified URL and returns the response body as a string.
   - **Use Case**: Submitting betting data or user actions to a server.

2. **`marmot_worker_post_json`**:
   - Sends a POST request with a JSON payload and optional headers, returning both the response body and response headers.
   - **Use Case**: Securely sending authenticated requests (e.g., with tokens) for casino transactions.

3. **`create_url_data_get_header`**:
   - Sends a GET request with custom headers and returns the response body and headers as JSON.
   - **Use Case**: Retrieving game odds, user balances, or server status from a casino API.

## Casino Scenario Usage

These functions are ideal for casino applications, such as:
- **Bet Submission**: Sending betting details to a server (`post_json`, `marmot_worker_post_json`).
- **Authenticated Requests**: Using headers for secure API calls, such as user authentication or transaction verification (`marmot_worker_post_json`).
- **Data Retrieval**: Fetching real-time game data or user information (`create_url_data_get_header`).

## Example Output

The output depends on the server at `http://127.0.0.1:10011/process?id=1` and the `e9571_http_pro_lib` implementation. Assuming a test server (as of 07:00 PM JST on August 14, 2025) responds with JSON, an example output might look like:

```
Testing post_json...
post_json Response: {"status": "success", "id": 1}

Testing marmot_worker_post_json...
marmot_worker_post_json Response: {"status": "success", "id": 1}
Headers: {"Content-Type": "application/json", "Server": "TestServer/1.0"}

Testing create_url_data_get_header...
create_url_data_get_header Response: {"status": "success", "id": 1}
Headers: {"Content-Type": "application/json", "Server": "TestServer/1.0"}
```

## Notes
- **Dependencies**: The code requires `e9571_http_pro_lib`, `serde_json`, and `tokio` for async operations.
- **Error Handling**: The code uses `Result` with a custom `Error` type from `e9571_http_pro_lib` for robust error handling.
- **Casino Context**: The functions are suitable for interacting with casino APIs for bet processing, user authentication, or data retrieval.
- **GitHub Rendering**: This Markdown uses Rust syntax highlighting, clear headings, and structured explanations for optimal display.
- **Security**: Ensure secure handling of headers (e.g., `Authorization` tokens) and validate URLs in production to prevent unauthorized access.
- **Server Availability**: The example assumes a local server at `http://127.0.0.1:10011`. Update the URL for actual use.