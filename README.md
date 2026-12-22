# API Automation

Postman collections with tests for REST, SOAP and GraphQL APIs.

| Folder | What it covers |
|---|---|
| `Rest APIs` | Library API (add, get and delete a book) and a Google OAuth 2.0 authorization code flow |
| `E2E Ecommerce API's` | Log in, create a product, order it, view the order and delete the product |
| `SOAP Service` | Number to words and number to dollars |
| `Graphql` | A GraphQL query and mutation; these two requests have no tests |

Each folder has a `Collection` and an `Environment` to import into Postman.

## Variables to set

No credentials are stored in the collections. Add these to your Postman environment before running them, and keep them out of exported files:

| Collection | Variables |
|---|---|
| `ecom` | `userEmail`, `userPassword` |
| `Oauth2.0` | `client_id`, `client_secret`, `auth_code`, `access_token` |

For the OAuth flow, open the `code` request URL in a browser, sign in, copy `code` from the redirect into `auth_code`, then send `accesstoken` and copy its result into `access_token`.
