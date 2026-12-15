---
updatedAt: 2026-12-15T08:46:45.000Z
agentTools:
  projectIndex: https://developer.remote.com/llms.txt
---

# Show form schema

Returns the json schema of a supported form. Possible form names are:
```
- address_details 
- administrative_details 
- bank_account_details 
- employment_basic_information 
- contractor_basic_information 
- contractor_contract_details 
- billing_address_details 
- contract_details 
- emergency_contact 
- emergency_contact_details 
- employment_document_details 
- engagement_agreement_details 
- personal_details 
- pricing_plan_details 
- company_basic_information 
- global_payroll_administrative_details 
- global_payroll_bank_account_details 
- global_payroll_basic_information 
- global_payroll_contract_details 
- global_payroll_federal_taxes 
- global_payroll_state_taxes 
- global_payroll_offboarding_country_details 
- global_payroll_offboarding_final_payment_details 
- global_payroll_personal_details 
- benefit_renewal_request 
- hris_personal_details 

```

Most forms require a company access token, as they are dependent on certain
properties of companies and their current employments. However, the `address_details`
and `company_basic_information` forms can be accessed using client_credentials
authentication (without a company).

The `global_payroll_contract_details` form requires the `employment_id` query parameter,
because its fields depend on the employment. For example, `overtime_eligible` is shown and
required only when the employment's legal entity is not on Time & Attendance 2.0. A request
without `employment_id` returns 400.

The `engagement_agreement_details` form takes an optional `employment_id`. With it, the schema
is returned only when that employment's contract takes engagement agreement details (in the
Czech Republic and Germany this depends on its hiring model); otherwise the response is 404. A
country without this form still returns 422, as for other forms.

The `administrative_details` form takes an optional `employment_id`. With it, the schema is
tailored to that employment: its legal entity, its status, its contract details and the
administrative details already saved for it. For example, in the United Kingdom stored values
such as the P45 figures are returned as hidden constants; in France and Italy some Remote legal
entities get extra fields; fields that can no longer change for an active employment are
returned read-only. The
employment must be a full-time EOR employment with an active contract in the requested country,
the employments that `PUT /v1/employments/{employment_id}/administrative-details` saves against
this form (otherwise 400). Because the schema
carries saved values, the caller needs a role with both the `people-employment` and the
`people-sensitive-details` read permissions (otherwise 403) whose data scope covers the
employment (otherwise 404). Saving the details takes `employee-administrative-details` update
instead, so a role may save them without being able to read this tailored schema.

The `global_payroll_administrative_details` form also takes an optional `employment_id`.
With it, customer-locked fields return the employment's saved administrative details as
read-only constants instead of null. The caller needs both `people-employment` and
`people-sensitive-details` read permissions on the same active role (otherwise 403), and
that role's data scope must cover the employment in the caller's company (otherwise 404).
These checks apply even when the integration's permission and data-scope enforcement settings
are off. Without `employment_id`, the country-level schema is unchanged and needs no
saved-details read permissions.

The `global_payroll_offboarding_country_details` form returns the country-specific questions
for offboarding a Global Payroll employee: the same questions the Remote employer offboarding
form asks in its "Country-specific details" step. It requires the `offboarding_type` query
parameter (`resignation`, `termination` or `mutual_agreement`), because some questions apply to
one type only; a request without it, or with another value, returns 400. Most countries have no
country-specific offboarding questions: for those the response is 422, as for other forms a
country doesn't have.

The `global_payroll_offboarding_final_payment_details` form returns the final payment questions
for offboarding a Global Payroll employee (unused time off, outstanding payments, notice pay,
severance): the same questions the Remote employer offboarding form asks in its "Final payment
details" step for that employee. It requires the `employment_id`, `offboarding_type`
(`resignation`, `termination`, `mutual_agreement`, `retirement` or `end_of_contract`),
`last_working_day` and `termination_date` query parameters; a request without one of them,
with another offboarding type or with a date not in `YYYY-MM-DD` format, returns 400. The
employment must be a Global Payroll employment of your company in the requested country, as for
`global_payroll_contract_details`. In the GBR and IRL termination schemas, the notice pay and
garden leave questions appear only when the termination date differs from the last working day.
For a UK employee on UK self-serve payroll, the schema leaves out the deductions that payroll
can't process yet, and its `x-rmt-meta` carries `ukSelfServeProcessing: true`. Sending these
answers when you start an offboarding through the API is not supported yet.

## Authentication

This endpoint accepts any one of the following token types:

- **Company-scoped access token** (`OAuth2AuthorizationCode`) — obtained by a company manager through the Authorization Code flow or the Refresh Token flow. See [Authentication for partners](https://developer.remote.com/docs/authentication-for-partners).
- **Company-scoped access token (assertion)** (`OAuth2CompanyManagerAssertion`) — obtained through the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant for a company manager. See [OAuth Assertion](https://developer.remote.com/docs/authorization-method-oauth-assertion).
- **Client credentials access token** (`OAuth2ClientCredentials`) — obtained through the Client Credentials flow or the Refresh Token flow. See [Authentication for partners](https://developer.remote.com/docs/authentication-for-partners).
- **Customer API token** (`CustomerAPIToken`) — generated by the customer on their Integration Settings page, with the scopes they choose there. See [Authorization for customers](https://developer.remote.com/docs/authorization-for-customers).

## Scopes

Any one of the scopes in a token type's row is enough. `all:read` and `all:write` work too.

| Token type | Category | Read only Scope | Write only Scope (read access implicit) |
|---|---|---|---|
| Company-scoped access token | Manage company resources (`company_admin`) | View forms (`form:read`) | - |
| Company-scoped access token (assertion) | Manage company resources (`company_admin`) | View forms (`form:read`) | - |
| Client credentials access token | Manage company resources (`company_admin`) | - | - |
| Customer API token | Manage company resources (`company_admin`) | View forms (`form:read`) | - |

# OpenAPI definition

````json
{
  "components": {
    "schemas": {
      "ActionError": {
        "properties": {
          "action": {
            "description": "The action that lead to the error message.",
            "type": "string"
          },
          "code": {
            "description": "An error code that describes the nature of the error.",
            "type": "string"
          },
          "message": {
            "description": "A developer friendly error message that gives details on what the error was and how it may be remedied.",
            "type": "string"
          }
        },
        "required": [
          "code",
          "message",
          "action"
        ],
        "title": "ActionError",
        "type": "object"
      },
      "CountryFormForbiddenResponse": {
        "description": "Returned when the token lacks a required scope or role, and, for `administrative_details` with an `employment_id`, when none of the roles the token acts with holds both the `people-employment` and the `people-sensitive-details` read permissions. An employment outside the data scope of those roles answers 404.",
        "example": {
          "message": "Your role does not permit this action. Contact your company admin to review your permissions."
        },
        "properties": {
          "message": {
            "type": "string"
          }
        },
        "required": [
          "message"
        ],
        "title": "CountryFormForbiddenResponse",
        "type": "object"
      },
      "NotFoundResponse": {
        "description": "Returned when the requested resource does not exist or is not accessible with the current authentication credentials.",
        "example": {
          "message": "{resource} not found"
        },
        "properties": {
          "message": {
            "description": "A message indicating which resource was not found.",
            "type": "string"
          }
        },
        "title": "NotFoundResponse",
        "type": "object"
      },
      "UnprocessableEntityResponse": {
        "anyOf": [
          {
            "properties": {
              "errors": {
                "type": "object"
              }
            },
            "required": [
              "errors"
            ],
            "type": "object"
          },
          {
            "properties": {
              "message": {
                "oneOf": [
                  {
                    "type": "string"
                  },
                  {
                    "$ref": "#/components/schemas/ParameterError"
                  },
                  {
                    "items": {
                      "$ref": "#/components/schemas/ParameterError"
                    },
                    "title": "ParameterErrors",
                    "type": "array"
                  },
                  {
                    "$ref": "#/components/schemas/ActionError"
                  },
                  {
                    "items": {
                      "$ref": "#/components/schemas/ActionError"
                    },
                    "title": "ActionErrors",
                    "type": "array"
                  }
                ]
              }
            },
            "required": [
              "message"
            ],
            "type": "object"
          }
        ],
        "example": {
          "errors": {
            "some_field": [
              "is invalid"
            ]
          },
          "message": "Invalid request parameters"
        },
        "title": "UnprocessableEntityResponse",
        "type": "object"
      },
      "CountryFormResponse": {
        "description": "Object with required and optional fields, its descriptions and suggested presentation.\n\nThe `contract_details` form asked with an `employment_id` can warn about the hourly rate.\nWhen the employment has a minimum hourly wage that does not block saving (for example a\ncollective agreement's), the schema's `allOf` carries one `if`/`then` entry per warning.\nEach sets `x-jsf-presentation.statement` on `hourly_gross_salary`, with `inputType`\n`statement`, `severity` `warning` and a `description` to show under the field while the\nrate is in the range its `if` describes. A warning never rejects the request. A rate below\na minimum that does block is still rejected when the contract details are saved.\n",
        "example": {
          "data": {
            "additionalProperties": false,
            "properties": {
              "address": {
                "description": "Your street name and house number. PO Box addresses are not supported.",
                "maxLength": 255,
                "title": "Address",
                "type": "string"
              },
              "address_line_2": {
                "description": "(Optional) For example, apartment, block, or building number.",
                "maxLength": 255,
                "title": "Address line 2",
                "type": "string"
              },
              "city": {
                "description": "Enter your city",
                "maxLength": 255,
                "title": "City",
                "type": "string"
              },
              "postal_code": {
                "description": "Enter zip or postal code",
                "maxLength": 255,
                "title": "Postal code",
                "type": "string"
              }
            },
            "required": [
              "address",
              "city",
              "postal_code"
            ],
            "type": "object"
          }
        },
        "properties": {
          "data": {
            "type": "object"
          }
        },
        "title": "CountryFormResponse",
        "type": "object"
      },
      "TooManyRequestsResponse": {
        "description": "Returned when the API rate limit has been exceeded (HTTP 429). Wait before retrying. Check the `Retry-After` response header for the recommended wait time.",
        "example": {
          "message": "Too many requests"
        },
        "properties": {
          "message": {
            "pattern": "Too many requests",
            "type": "string"
          }
        },
        "title": "TooManyRequestsResponse",
        "type": "object"
      },
      "BadRequestResponse": {
        "description": "Returned when the request is malformed or contains invalid parameters. The message may be a simple string or a structured object with a code and detailed message.",
        "example": {
          "errors": {
            "cursor": [
              "is invalid"
            ]
          },
          "message": "Invalid request parameters"
        },
        "oneOf": [
          {
            "properties": {
              "message": {
                "description": "A human-readable error message describing what was wrong with the request.",
                "type": "string"
              }
            },
            "required": [
              "message"
            ],
            "type": "object"
          },
          {
            "properties": {
              "message": {
                "properties": {
                  "code": {
                    "type": "string"
                  },
                  "message": {
                    "type": "string"
                  }
                },
                "required": [
                  "code",
                  "message"
                ],
                "type": "object"
              }
            },
            "type": "object"
          }
        ],
        "title": "BadRequestResponse",
        "type": "object"
      },
      "UnauthorizedResponse": {
        "description": "Returned when the request does not include valid authentication credentials. Ensure you are passing a valid OAuth2 access token or API token in the Authorization header.",
        "example": {
          "message": "Unauthorized"
        },
        "properties": {
          "message": {
            "pattern": "Unauthorized",
            "type": "string"
          }
        },
        "required": [
          "message"
        ],
        "title": "UnauthorizedResponse",
        "type": "object"
      },
      "ParameterError": {
        "example": {
          "code": "invalid_param",
          "message": "Invalid parameter",
          "param": "employment_id"
        },
        "properties": {
          "code": {
            "description": "An error code that describes the nature of the error.",
            "type": "string"
          },
          "message": {
            "description": "A developer friendly error message that gives details on what the error was and how it may be remedied.",
            "type": "string"
          },
          "param": {
            "description": "The parameter that lead to the error message.",
            "type": "string"
          }
        },
        "required": [
          "code",
          "message",
          "param"
        ],
        "title": "ParameterError",
        "type": "object"
      }
    },
    "securitySchemes": {
      "CustomerAPIToken": {
        "description": "Authenticate using API Key generated by the customer in their Integration Settings page.\n\nUser-scoped tokens are rejected with `401 Unauthorized` if any login on the authorizing user's account is blocked.\n",
        "scheme": "bearer",
        "type": "http"
      },
      "OAuth2": {
        "description": "Authenticate using OAuth 2.0 protocol.\n\nUser-scoped tokens are rejected with `401 Unauthorized` if any login on the authorizing user's\naccount is blocked. Client-credentials tokens are unaffected.\n",
        "flows": {
          "authorizationCode": {
            "authorizationUrl": "/auth/oauth2/authorize",
            "scopes": {
              "company_department:read": "View departments: Read and list company departments",
              "webhook:write": "Manage webhooks: Set webhook callbacks and replay webhooks",
              "magic_link:write": "Create magic links: Create magic links",
              "offboarding:write": "Manage offboarding: Creates offboarding requests",
              "custom_field:write": "Manage custom fields: Create custom fields",
              "address:write": "Manage addresses: Create and update employee residential address",
              "expense:read": "View expenses: List and read expenses",
              "employment:write": "Manage employments: Create and update employments",
              "identity_verification:write": "Manage identity verification: Write identity verification data",
              "timesheet:write": "Manage timesheets: Create timesheets",
              "travel_letter:write": "Manage travel letters: Create travel letters",
              "all:read": "Read only: List and retrieve information about all resources",
              "incentive:read": "View incentives: List incentives and recurring incentives",
              "personal_detail:read": "View personal details: Read employee personal information",
              "invoices:write": "Manage invoices: Create invoices",
              "work_authorization:write": "Manage work authorizations: Create work authorization requests",
              "timeoff:write": "Manage timeoffs: Create, update and cancel timeoffs",
              "company_structure:read": "View company structure: Show company structure",
              "benefit_renewal:write": "Manage benefit renewals: Update benefit renewal requests",
              "benefit_offer:read": "View benefit offers: List benefit offers",
              "employment_documents": "Manage employment documents: Manage employment documents",
              "onboarding:write": "Manage onboarding: Cancel onboarding",
              "https://gateway.remote.com/company.manage": "Legacy scope. A new request for it gets `all:write`; tokens authorized before late March 2026 may still hold it. Many endpoints accept it, but not all: see the endpoint's `security` in the OpenAPI file",
              "project:write": "Manage projects: Create and update company projects and their leads and team members",
              "pay_in_details:read": "View pay-in details: Read the payment reference and Remote's bank details for paying contractor invoices",
              "payroll_run:read": "View payroll runs: List and show payroll runs",
              "risk_reserve:write": "Manage risk reserves: Create risk reserves for a company",
              "invoices": "Manage invoices: Manage invoices",
              "resignation_letter:read": "View resignation letters: Read resignation letters",
              "resignation:read": "View resignations: Read resignation requests",
              "convert_currency:read": "Convert currencies: Convert currencies",
              "all:write": "Full Access: Grant access to all scopes based on your current role permissions",
              "https://gateway.remote.com/employment.manage": "Legacy scope. A new request for it gets `all:write`; tokens authorized before late March 2026 may still hold it. Many endpoints accept it, but not all: see the endpoint's `security` in the OpenAPI file",
              "employments": "Manage employments: Create and manage employments",
              "probation_document:read": "View probation documents: Read probation completion letters and probation extensions documents",
              "company_admin": "Manage company resources: Create and manage company resources",
              "payroll": "Manage payroll runs: Manage payroll runs and calendars",
              "help_center_article:read": "View help articles: Read help center articles",
              "timesheet:read": "View timesheets: Read timesheets",
              "custom_field_value:write": "Manage custom field values: Create custom field values",
              "company_currencies:read": "View company currencies: List company supported currencies",
              "payslip:read": "View payslips: List and show employee's payslip",
              "pay_item:write": "Manage pay items: Create pay items for employments",
              "resignation:write": "Manage resignations: Validate resignation requests",
              "custom_field:read": "View custom fields: List custom fields",
              "payroll_calendar:read": "View payroll calendars: List payroll calendars",
              "contract_amendment:write": "Manage contract amendments: Create contract amendments",
              "offboarding:read": "View offboarding requests: Read and list offboarding requests",
              "timeoff:read": "View timeoffs: Read and list timeoffs",
              "pay_in_details": "View pay-in bank details: Read the payment reference and Remote's receiving bank accounts for paying invoices",
              "probation_document:write": "Manage probation documents: Create probation completion letters and probation extensions documents",
              "country:read": "View countries: Read and list countries",
              "webhook:read": "View webhooks: Read webhooks callback logs",
              "company_department:write": "Manage departments: Create company departments",
              "company_manager:read": "View managers: Read and list company managers",
              "pay_item:read": "View pay items: List pay items for employments",
              "contract_amendment:read": "View contract amendments: List and show contract amendments",
              "company:read": "View companies: Read and list companies",
              "sso_configuration:write": "Manage SSO: Set SSO configuration",
              "benefit_offer:write": "Manage benefit offers: Create benefit offers",
              "contract_eligibility:write": "Manage contract eligibility: Create contract eligibility for an employment",
              "benefit_renewal:read": "View benefit renewals: List benefit renewal requests",
              "background_check:read": "View background checks: Read and show background check requests",
              "custom_field_value:read": "View custom field values: List custom field values",
              "expense:write": "Manage expenses: Create expenses",
              "identity_verification:read": "View identity verification: Read identity verification data",
              "address:read": "View addresses: Read employee residential address",
              "document:write": "Manage documents: Write and update documents",
              "time_and_attendance": "Manage timeoffs: Manage timeoffs, leave-policies and timesheets",
              "employment_payments": "Manage expenses: Manage expenses and incentives",
              "form:read": "View forms: Read json schema forms",
              "work_authorization:read": "View work authorizations: List work authorization requests",
              "invoices:read": "View invoices: Read and list invoices",
              "incentive:write": "Manage incentives: Create incentives",
              "employment:read": "View employments: List and read employments",
              "contract:read": "View contracts: List employment contracts",
              "projects": "Manage projects: Create and manage company projects and their leads and team members",
              "company_manager:write": "Manage managers: Create and delete company managers",
              "travel_letter:read": "View travel letters: Read travel letters",
              "project:read": "View projects: List and read company projects",
              "document:read": "View documents: Read and list documents",
              "sso_configuration:read": "View SSO configuration: Read SSO configuration"
            },
            "tokenUrl": "/auth/oauth2/token"
          },
          "clientCredentials": {
            "scopes": {
              "all:read": "Read only: List and retrieve information about all resources",
              "all:write": "Full Access: Grant access to all scopes based on your current role permissions",
              "company:read": "View companies: Read and list companies",
              "company:write": "Manage companies: Create, Read and update companies",
              "company_admin": "Manage company resources: Create and manage company resources",
              "company_management": "Manage companies: Create and manage companies",
              "convert_currency:read": "Convert currencies: Convert currencies",
              "country:read": "View countries: Read and list countries",
              "employment_documents": "Manage employment documents: Manage employment documents",
              "employment_payments": "Manage expenses: Manage expenses and incentives",
              "employments": "Manage employments: Create and manage employments",
              "help_center_article:read": "View help articles: Read help center articles",
              "https://gateway.remote.com/company.manage": "Legacy scope, kept as sent. Some endpoints accept it, not all: see the endpoint's `security` in the OpenAPI file",
              "https://gateway.remote.com/employment.manage": "Legacy scope, kept as sent. Some endpoints accept it, not all: see the endpoint's `security` in the OpenAPI file",
              "invoices": "Manage invoices: Manage invoices",
              "payroll": "Manage payroll runs: Manage payroll runs and calendars",
              "payroll_calendar:read": "View payroll calendars: List payroll calendars",
              "pricing_plan:read": "View pricing plans: List pricing plans",
              "pricing_plan:write": "Manage pricing plans: Create pricing plans",
              "time_and_attendance": "Manage timeoffs: Manage timeoffs, leave-policies and timesheets",
              "webhook:read": "View webhooks: Read webhooks callback logs",
              "webhook:write": "Manage webhooks: Set webhook callbacks and replay webhooks"
            },
            "tokenUrl": "/auth/oauth2/token"
          }
        },
        "type": "oauth2"
      },
      "OAuth2AuthorizationCode": {
        "description": "Authenticate as the token authorizer using `authorization_code` / `refresh_token` grants in the OAuth 2.0 protocol.\n\nUser-scoped tokens are rejected with `401 Unauthorized` if any login on the authorizing user's account is blocked.\n",
        "flows": {
          "authorizationCode": {
            "authorizationUrl": "/auth/oauth2/authorize",
            "refreshUrl": "/auth/oauth2/token",
            "scopes": {
              "company_department:read": "View departments: Read and list company departments",
              "webhook:write": "Manage webhooks: Set webhook callbacks and replay webhooks",
              "magic_link:write": "Create magic links: Create magic links",
              "offboarding:write": "Manage offboarding: Creates offboarding requests",
              "custom_field:write": "Manage custom fields: Create custom fields",
              "address:write": "Manage addresses: Create and update employee residential address",
              "expense:read": "View expenses: List and read expenses",
              "employment:write": "Manage employments: Create and update employments",
              "identity_verification:write": "Manage identity verification: Write identity verification data",
              "timesheet:write": "Manage timesheets: Create timesheets",
              "travel_letter:write": "Manage travel letters: Create travel letters",
              "all:read": "Read only: List and retrieve information about all resources",
              "incentive:read": "View incentives: List incentives and recurring incentives",
              "personal_detail:read": "View personal details: Read employee personal information",
              "invoices:write": "Manage invoices: Create invoices",
              "work_authorization:write": "Manage work authorizations: Create work authorization requests",
              "timeoff:write": "Manage timeoffs: Create, update and cancel timeoffs",
              "company_structure:read": "View company structure: Show company structure",
              "benefit_renewal:write": "Manage benefit renewals: Update benefit renewal requests",
              "benefit_offer:read": "View benefit offers: List benefit offers",
              "employment_documents": "Manage employment documents: Manage employment documents",
              "onboarding:write": "Manage onboarding: Cancel onboarding",
              "https://gateway.remote.com/company.manage": "Legacy scope. A new request for it gets `all:write`; tokens authorized before late March 2026 may still hold it. Many endpoints accept it, but not all: see the endpoint's `security` in the OpenAPI file",
              "project:write": "Manage projects: Create and update company projects and their leads and team members",
              "pay_in_details:read": "View pay-in details: Read the payment reference and Remote's bank details for paying contractor invoices",
              "payroll_run:read": "View payroll runs: List and show payroll runs",
              "risk_reserve:write": "Manage risk reserves: Create risk reserves for a company",
              "invoices": "Manage invoices: Manage invoices",
              "resignation_letter:read": "View resignation letters: Read resignation letters",
              "resignation:read": "View resignations: Read resignation requests",
              "convert_currency:read": "Convert currencies: Convert currencies",
              "all:write": "Full Access: Grant access to all scopes based on your current role permissions",
              "https://gateway.remote.com/employment.manage": "Legacy scope. A new request for it gets `all:write`; tokens authorized before late March 2026 may still hold it. Many endpoints accept it, but not all: see the endpoint's `security` in the OpenAPI file",
              "employments": "Manage employments: Create and manage employments",
              "probation_document:read": "View probation documents: Read probation completion letters and probation extensions documents",
              "company_admin": "Manage company resources: Create and manage company resources",
              "payroll": "Manage payroll runs: Manage payroll runs and calendars",
              "help_center_article:read": "View help articles: Read help center articles",
              "timesheet:read": "View timesheets: Read timesheets",
              "custom_field_value:write": "Manage custom field values: Create custom field values",
              "company_currencies:read": "View company currencies: List company supported currencies",
              "payslip:read": "View payslips: List and show employee's payslip",
              "pay_item:write": "Manage pay items: Create pay items for employments",
              "resignation:write": "Manage resignations: Validate resignation requests",
              "custom_field:read": "View custom fields: List custom fields",
              "payroll_calendar:read": "View payroll calendars: List payroll calendars",
              "contract_amendment:write": "Manage contract amendments: Create contract amendments",
              "offboarding:read": "View offboarding requests: Read and list offboarding requests",
              "timeoff:read": "View timeoffs: Read and list timeoffs",
              "pay_in_details": "View pay-in bank details: Read the payment reference and Remote's receiving bank accounts for paying invoices",
              "probation_document:write": "Manage probation documents: Create probation completion letters and probation extensions documents",
              "country:read": "View countries: Read and list countries",
              "webhook:read": "View webhooks: Read webhooks callback logs",
              "company_department:write": "Manage departments: Create company departments",
              "company_manager:read": "View managers: Read and list company managers",
              "pay_item:read": "View pay items: List pay items for employments",
              "contract_amendment:read": "View contract amendments: List and show contract amendments",
              "company:read": "View companies: Read and list companies",
              "sso_configuration:write": "Manage SSO: Set SSO configuration",
              "benefit_offer:write": "Manage benefit offers: Create benefit offers",
              "contract_eligibility:write": "Manage contract eligibility: Create contract eligibility for an employment",
              "benefit_renewal:read": "View benefit renewals: List benefit renewal requests",
              "background_check:read": "View background checks: Read and show background check requests",
              "custom_field_value:read": "View custom field values: List custom field values",
              "expense:write": "Manage expenses: Create expenses",
              "identity_verification:read": "View identity verification: Read identity verification data",
              "address:read": "View addresses: Read employee residential address",
              "document:write": "Manage documents: Write and update documents",
              "time_and_attendance": "Manage timeoffs: Manage timeoffs, leave-policies and timesheets",
              "employment_payments": "Manage expenses: Manage expenses and incentives",
              "form:read": "View forms: Read json schema forms",
              "work_authorization:read": "View work authorizations: List work authorization requests",
              "invoices:read": "View invoices: Read and list invoices",
              "incentive:write": "Manage incentives: Create incentives",
              "employment:read": "View employments: List and read employments",
              "contract:read": "View contracts: List employment contracts",
              "projects": "Manage projects: Create and manage company projects and their leads and team members",
              "company_manager:write": "Manage managers: Create and delete company managers",
              "travel_letter:read": "View travel letters: Read travel letters",
              "project:read": "View projects: List and read company projects",
              "document:read": "View documents: Read and list documents",
              "sso_configuration:read": "View SSO configuration: Read SSO configuration"
            },
            "tokenUrl": "/auth/oauth2/token"
          }
        },
        "type": "oauth2"
      },
      "OAuth2ClientCredentials": {
        "description": "Authenticate using `client_credentials` grant in the OAuth 2.0 protocol.\n",
        "flows": {
          "clientCredentials": {
            "scopes": {
              "all:read": "Read only: List and retrieve information about all resources",
              "all:write": "Full Access: Grant access to all scopes based on your current role permissions",
              "company:read": "View companies: Read and list companies",
              "company:write": "Manage companies: Create, Read and update companies",
              "company_admin": "Manage company resources: Create and manage company resources",
              "company_management": "Manage companies: Create and manage companies",
              "convert_currency:read": "Convert currencies: Convert currencies",
              "country:read": "View countries: Read and list countries",
              "employment_documents": "Manage employment documents: Manage employment documents",
              "employment_payments": "Manage expenses: Manage expenses and incentives",
              "employments": "Manage employments: Create and manage employments",
              "help_center_article:read": "View help articles: Read help center articles",
              "https://gateway.remote.com/company.manage": "Legacy scope, kept as sent. Some endpoints accept it, not all: see the endpoint's `security` in the OpenAPI file",
              "https://gateway.remote.com/employment.manage": "Legacy scope, kept as sent. Some endpoints accept it, not all: see the endpoint's `security` in the OpenAPI file",
              "invoices": "Manage invoices: Manage invoices",
              "payroll": "Manage payroll runs: Manage payroll runs and calendars",
              "payroll_calendar:read": "View payroll calendars: List payroll calendars",
              "pricing_plan:read": "View pricing plans: List pricing plans",
              "pricing_plan:write": "Manage pricing plans: Create pricing plans",
              "time_and_attendance": "Manage timeoffs: Manage timeoffs, leave-policies and timesheets",
              "webhook:read": "View webhooks: Read webhooks callback logs",
              "webhook:write": "Manage webhooks: Set webhook callbacks and replay webhooks"
            },
            "tokenUrl": "/auth/oauth2/token"
          }
        },
        "type": "oauth2"
      },
      "OAuth2CompanyManagerAssertion": {
        "description": "Authenticate as a company manager using the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant in the OAuth2 protocol,\nwith an assertion whose subject is `urn:remote-api:company-manager:user:<user_id>`, where `<user_id>` is the\ncompany manager's Remote `user_id`. Each user belongs to one company.\n\nUser-scoped tokens are rejected with `401 Unauthorized` if any login on the authorizing user's account is blocked.\n\nOpenAPI has no flow type for this grant, so it is declared as a client credentials flow. Request the token\nfrom the token URL with this grant type and a signed assertion, not with `client_credentials`.\n\nRemote must allow the integration to act on behalf of users, and the integration must manage the user's company.\nRemote can also limit an integration to grants that carry a user's consent, such as the Authorization Code flow;\nthis grant is then refused.\n\nThe token acts as that company manager, and is accepted wherever a company manager's token from the\nAuthorization Code flow is.\n",
        "flows": {
          "clientCredentials": {
            "scopes": {
              "company_department:read": "View departments: Read and list company departments",
              "webhook:write": "Manage webhooks: Set webhook callbacks and replay webhooks",
              "magic_link:write": "Create magic links: Create magic links",
              "offboarding:write": "Manage offboarding: Creates offboarding requests",
              "custom_field:write": "Manage custom fields: Create custom fields",
              "address:write": "Manage addresses: Create and update employee residential address",
              "expense:read": "View expenses: List and read expenses",
              "employment:write": "Manage employments: Create and update employments",
              "identity_verification:write": "Manage identity verification: Write identity verification data",
              "timesheet:write": "Manage timesheets: Create timesheets",
              "travel_letter:write": "Manage travel letters: Create travel letters",
              "all:read": "Read only: List and retrieve information about all resources",
              "incentive:read": "View incentives: List incentives and recurring incentives",
              "personal_detail:read": "View personal details: Read employee personal information",
              "invoices:write": "Manage invoices: Create invoices",
              "work_authorization:write": "Manage work authorizations: Create work authorization requests",
              "timeoff:write": "Manage timeoffs: Create, update and cancel timeoffs",
              "company_structure:read": "View company structure: Show company structure",
              "benefit_renewal:write": "Manage benefit renewals: Update benefit renewal requests",
              "benefit_offer:read": "View benefit offers: List benefit offers",
              "employment_documents": "Manage employment documents: Manage employment documents",
              "onboarding:write": "Manage onboarding: Cancel onboarding",
              "https://gateway.remote.com/company.manage": "Legacy scope. A request that includes it gets a token with only `all:write`, so no assertion token holds it. Request `all:write` or a narrower scope instead",
              "project:write": "Manage projects: Create and update company projects and their leads and team members",
              "pay_in_details:read": "View pay-in details: Read the payment reference and Remote's bank details for paying contractor invoices",
              "payroll_run:read": "View payroll runs: List and show payroll runs",
              "risk_reserve:write": "Manage risk reserves: Create risk reserves for a company",
              "invoices": "Manage invoices: Manage invoices",
              "resignation_letter:read": "View resignation letters: Read resignation letters",
              "resignation:read": "View resignations: Read resignation requests",
              "convert_currency:read": "Convert currencies: Convert currencies",
              "all:write": "Full Access: Grant access to all scopes based on your current role permissions",
              "https://gateway.remote.com/employment.manage": "Legacy scope. A request that includes it gets a token with only `all:write`, so no assertion token holds it. Request `all:write` or a narrower scope instead",
              "employments": "Manage employments: Create and manage employments",
              "probation_document:read": "View probation documents: Read probation completion letters and probation extensions documents",
              "company_admin": "Manage company resources: Create and manage company resources",
              "payroll": "Manage payroll runs: Manage payroll runs and calendars",
              "help_center_article:read": "View help articles: Read help center articles",
              "timesheet:read": "View timesheets: Read timesheets",
              "custom_field_value:write": "Manage custom field values: Create custom field values",
              "company_currencies:read": "View company currencies: List company supported currencies",
              "payslip:read": "View payslips: List and show employee's payslip",
              "pay_item:write": "Manage pay items: Create pay items for employments",
              "resignation:write": "Manage resignations: Validate resignation requests",
              "custom_field:read": "View custom fields: List custom fields",
              "payroll_calendar:read": "View payroll calendars: List payroll calendars",
              "contract_amendment:write": "Manage contract amendments: Create contract amendments",
              "offboarding:read": "View offboarding requests: Read and list offboarding requests",
              "timeoff:read": "View timeoffs: Read and list timeoffs",
              "pay_in_details": "View pay-in bank details: Read the payment reference and Remote's receiving bank accounts for paying invoices",
              "probation_document:write": "Manage probation documents: Create probation completion letters and probation extensions documents",
              "country:read": "View countries: Read and list countries",
              "webhook:read": "View webhooks: Read webhooks callback logs",
              "company_department:write": "Manage departments: Create company departments",
              "company_manager:read": "View managers: Read and list company managers",
              "pay_item:read": "View pay items: List pay items for employments",
              "contract_amendment:read": "View contract amendments: List and show contract amendments",
              "company:read": "View companies: Read and list companies",
              "sso_configuration:write": "Manage SSO: Set SSO configuration",
              "benefit_offer:write": "Manage benefit offers: Create benefit offers",
              "contract_eligibility:write": "Manage contract eligibility: Create contract eligibility for an employment",
              "benefit_renewal:read": "View benefit renewals: List benefit renewal requests",
              "background_check:read": "View background checks: Read and show background check requests",
              "custom_field_value:read": "View custom field values: List custom field values",
              "expense:write": "Manage expenses: Create expenses",
              "identity_verification:read": "View identity verification: Read identity verification data",
              "address:read": "View addresses: Read employee residential address",
              "document:write": "Manage documents: Write and update documents",
              "time_and_attendance": "Manage timeoffs: Manage timeoffs, leave-policies and timesheets",
              "employment_payments": "Manage expenses: Manage expenses and incentives",
              "form:read": "View forms: Read json schema forms",
              "work_authorization:read": "View work authorizations: List work authorization requests",
              "invoices:read": "View invoices: Read and list invoices",
              "incentive:write": "Manage incentives: Create incentives",
              "employment:read": "View employments: List and read employments",
              "contract:read": "View contracts: List employment contracts",
              "projects": "Manage projects: Create and manage company projects and their leads and team members",
              "company_manager:write": "Manage managers: Create and delete company managers",
              "travel_letter:read": "View travel letters: Read travel letters",
              "project:read": "View projects: List and read company projects",
              "document:read": "View documents: Read and list documents",
              "sso_configuration:read": "View SSO configuration: Read SSO configuration"
            },
            "tokenUrl": "/auth/oauth2/token",
            "x-grantType": "urn:ietf:params:oauth:grant-type:jwt-bearer"
          }
        },
        "type": "oauth2"
      }
    }
  },
  "info": {
    "title": "Getting Started",
    "version": "2.0.0"
  },
  "openapi": "3.1.0",
  "paths": {
    "/v1/countries/{country_code}/{form}": {
      "get": {
        "callbacks": {},
        "deprecated": false,
        "description": "Returns the json schema of a supported form. Possible form names are:\n```\n- address_details \n- administrative_details \n- bank_account_details \n- employment_basic_information \n- contractor_basic_information \n- contractor_contract_details \n- billing_address_details \n- contract_details \n- emergency_contact \n- emergency_contact_details \n- employment_document_details \n- engagement_agreement_details \n- personal_details \n- pricing_plan_details \n- company_basic_information \n- global_payroll_administrative_details \n- global_payroll_bank_account_details \n- global_payroll_basic_information \n- global_payroll_contract_details \n- global_payroll_federal_taxes \n- global_payroll_state_taxes \n- global_payroll_offboarding_country_details \n- global_payroll_offboarding_final_payment_details \n- global_payroll_personal_details \n- benefit_renewal_request \n- hris_personal_details \n\n```\n\nMost forms require a company access token, as they are dependent on certain\nproperties of companies and their current employments. However, the `address_details`\nand `company_basic_information` forms can be accessed using client_credentials\nauthentication (without a company).\n\nThe `global_payroll_contract_details` form requires the `employment_id` query parameter,\nbecause its fields depend on the employment. For example, `overtime_eligible` is shown and\nrequired only when the employment's legal entity is not on Time & Attendance 2.0. A request\nwithout `employment_id` returns 400.\n\nThe `engagement_agreement_details` form takes an optional `employment_id`. With it, the schema\nis returned only when that employment's contract takes engagement agreement details (in the\nCzech Republic and Germany this depends on its hiring model); otherwise the response is 404. A\ncountry without this form still returns 422, as for other forms.\n\nThe `administrative_details` form takes an optional `employment_id`. With it, the schema is\ntailored to that employment: its legal entity, its status, its contract details and the\nadministrative details already saved for it. For example, in the United Kingdom stored values\nsuch as the P45 figures are returned as hidden constants; in France and Italy some Remote legal\nentities get extra fields; fields that can no longer change for an active employment are\nreturned read-only. The\nemployment must be a full-time EOR employment with an active contract in the requested country,\nthe employments that `PUT /v1/employments/{employment_id}/administrative-details` saves against\nthis form (otherwise 400). Because the schema\ncarries saved values, the caller needs a role with both the `people-employment` and the\n`people-sensitive-details` read permissions (otherwise 403) whose data scope covers the\nemployment (otherwise 404). Saving the details takes `employee-administrative-details` update\ninstead, so a role may save them without being able to read this tailored schema.\n\nThe `global_payroll_administrative_details` form also takes an optional `employment_id`.\nWith it, customer-locked fields return the employment's saved administrative details as\nread-only constants instead of null. The caller needs both `people-employment` and\n`people-sensitive-details` read permissions on the same active role (otherwise 403), and\nthat role's data scope must cover the employment in the caller's company (otherwise 404).\nThese checks apply even when the integration's permission and data-scope enforcement settings\nare off. Without `employment_id`, the country-level schema is unchanged and needs no\nsaved-details read permissions.\n\nThe `global_payroll_offboarding_country_details` form returns the country-specific questions\nfor offboarding a Global Payroll employee: the same questions the Remote employer offboarding\nform asks in its \"Country-specific details\" step. It requires the `offboarding_type` query\nparameter (`resignation`, `termination` or `mutual_agreement`), because some questions apply to\none type only; a request without it, or with another value, returns 400. Most countries have no\ncountry-specific offboarding questions: for those the response is 422, as for other forms a\ncountry doesn't have.\n\nThe `global_payroll_offboarding_final_payment_details` form returns the final payment questions\nfor offboarding a Global Payroll employee (unused time off, outstanding payments, notice pay,\nseverance): the same questions the Remote employer offboarding form asks in its \"Final payment\ndetails\" step for that employee. It requires the `employment_id`, `offboarding_type`\n(`resignation`, `termination`, `mutual_agreement`, `retirement` or `end_of_contract`),\n`last_working_day` and `termination_date` query parameters; a request without one of them,\nwith another offboarding type or with a date not in `YYYY-MM-DD` format, returns 400. The\nemployment must be a Global Payroll employment of your company in the requested country, as for\n`global_payroll_contract_details`. In the GBR and IRL termination schemas, the notice pay and\ngarden leave questions appear only when the termination date differs from the last working day.\nFor a UK employee on UK self-serve payroll, the schema leaves out the deductions that payroll\ncan't process yet, and its `x-rmt-meta` carries `ukSelfServeProcessing: true`. Sending these\nanswers when you start an offboarding through the API is not supported yet.\n\n## Authentication\n\nThis endpoint accepts any one of the following token types:\n\n- **Company-scoped access token** (`OAuth2AuthorizationCode`) — obtained by a company manager through the Authorization Code flow or the Refresh Token flow. See [Authentication for partners](https://developer.remote.com/docs/authentication-for-partners).\n- **Company-scoped access token (assertion)** (`OAuth2CompanyManagerAssertion`) — obtained through the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant for a company manager. See [OAuth Assertion](https://developer.remote.com/docs/authorization-method-oauth-assertion).\n- **Client credentials access token** (`OAuth2ClientCredentials`) — obtained through the Client Credentials flow or the Refresh Token flow. See [Authentication for partners](https://developer.remote.com/docs/authentication-for-partners).\n- **Customer API token** (`CustomerAPIToken`) — generated by the customer on their Integration Settings page, with the scopes they choose there. See [Authorization for customers](https://developer.remote.com/docs/authorization-for-customers).\n\n## Scopes\n\nAny one of the scopes in a token type's row is enough. `all:read` and `all:write` work too.\n\n| Token type | Category | Read only Scope | Write only Scope (read access implicit) |\n|---|---|---|---|\n| Company-scoped access token | Manage company resources (`company_admin`) | View forms (`form:read`) | - |\n| Company-scoped access token (assertion) | Manage company resources (`company_admin`) | View forms (`form:read`) | - |\n| Client credentials access token | Manage company resources (`company_admin`) | - | - |\n| Customer API token | Manage company resources (`company_admin`) | View forms (`form:read`) | - |",
        "operationId": "get_v1_countries_country_code_form",
        "parameters": [
          {
            "description": "An access token of one of the types listed in this endpoint's Authentication section, as `Bearer <ACCESS TOKEN>`.\n\nA token from the Refresh Token flow is of the same type as the token issued with that refresh token.\n",
            "example": "Bearer ACCESS_TOKEN",
            "in": "header",
            "name": "Authorization",
            "required": true,
            "schema": {
              "type": "string"
            }
          },
          {
            "description": "Country code according to ISO 3-digit alphabetic codes",
            "example": "PRT",
            "in": "path",
            "name": "country_code",
            "required": true,
            "schema": {
              "type": "string"
            },
            "x-safe": true
          },
          {
            "description": "Name of the desired form",
            "example": "address_details",
            "in": "path",
            "name": "form",
            "required": true,
            "schema": {
              "type": "string"
            },
            "x-safe": true
          },
          {
            "description": "Required for `contract_amendment`, `global_payroll_contract_details`, `global_payroll_offboarding_final_payment_details` and `global_payroll_state_taxes` forms. Optional for `contract_details`, `administrative_details` and `global_payroll_administrative_details`, where it tailors the schema to that employment, and for `engagement_agreement_details`, where the schema is returned only if that employment's contract takes engagement agreement details. Both administrative-details forms require people-employment and people-sensitive-details read on the same active role whose data scope covers the employment to return saved details.",
            "example": "663e0b79-c893-45ff-a1b2-f6dcabc098b5",
            "in": "query",
            "name": "employment_id",
            "required": false,
            "schema": {
              "type": "string"
            }
          },
          {
            "description": "Two-letter US state code. Required for `global_payroll_state_taxes` (e.g. `NY`).",
            "example": "NY",
            "in": "query",
            "name": "jurisdiction",
            "required": false,
            "schema": {
              "type": "string"
            }
          },
          {
            "description": "Required for `global_payroll_offboarding_country_details`, one of `resignation`, `termination` or `mutual_agreement`, and for `global_payroll_offboarding_final_payment_details`, which also takes `retirement` and `end_of_contract`.",
            "example": "termination",
            "in": "query",
            "name": "offboarding_type",
            "required": false,
            "schema": {
              "type": "string"
            }
          },
          {
            "description": "Required for `global_payroll_offboarding_final_payment_details`. The employee's last working day, in `YYYY-MM-DD` format.",
            "example": "2027-01-15",
            "in": "query",
            "name": "last_working_day",
            "required": false,
            "schema": {
              "type": "string"
            }
          },
          {
            "description": "Required for `global_payroll_offboarding_final_payment_details`. The employee's termination date, the last day of their employment, in `YYYY-MM-DD` format.",
            "example": "2027-01-31",
            "in": "query",
            "name": "termination_date",
            "required": false,
            "schema": {
              "type": "string"
            }
          },
          {
            "description": "FOR TESTING PURPOSES ONLY: Include scheduled benefit groups.",
            "example": false,
            "in": "query",
            "name": "only_for_testing_include_scheduled_benefit_groups",
            "required": false,
            "schema": {
              "type": "boolean"
            }
          },
          {
            "description": "Skips the dynamic benefits part of the schema if set. To be used when benefits are set via its own API.",
            "example": true,
            "in": "query",
            "name": "skip_benefits",
            "required": false,
            "schema": {
              "type": "boolean"
            }
          },
          {
            "description": "Version of the form schema",
            "example": 1,
            "in": "query",
            "name": "json_schema_version",
            "required": false,
            "schema": {
              "default": "latest",
              "oneOf": [
                {
                  "description": "Specific version number",
                  "minimum": 1,
                  "type": "integer"
                },
                {
                  "description": "Use latest version",
                  "enum": [
                    "latest"
                  ],
                  "type": "string"
                }
              ]
            }
          }
        ],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/CountryFormResponse"
                }
              }
            },
            "description": "Success"
          },
          "400": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/BadRequestResponse"
                }
              }
            },
            "description": "Bad Request"
          },
          "401": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/UnauthorizedResponse"
                }
              }
            },
            "description": "Unauthorized"
          },
          "403": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/CountryFormForbiddenResponse"
                }
              }
            },
            "description": "Forbidden"
          },
          "404": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/NotFoundResponse"
                }
              }
            },
            "description": "Not Found"
          },
          "422": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/UnprocessableEntityResponse"
                }
              }
            },
            "description": "Unprocessable Entity"
          },
          "429": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/TooManyRequestsResponse"
                }
              }
            },
            "description": "Too Many Requests"
          }
        },
        "security": [
          {
            "OAuth2AuthorizationCode": [
              "https://gateway.remote.com/company.manage"
            ]
          },
          {
            "OAuth2AuthorizationCode": [
              "form:read"
            ]
          },
          {
            "OAuth2AuthorizationCode": [
              "all:read"
            ]
          },
          {
            "OAuth2AuthorizationCode": [
              "all:write"
            ]
          },
          {
            "OAuth2CompanyManagerAssertion": [
              "form:read"
            ]
          },
          {
            "OAuth2CompanyManagerAssertion": [
              "all:read"
            ]
          },
          {
            "OAuth2CompanyManagerAssertion": [
              "all:write"
            ]
          },
          {
            "OAuth2ClientCredentials": [
              "https://gateway.remote.com/company.manage"
            ]
          },
          {
            "OAuth2ClientCredentials": [
              "company_admin"
            ]
          },
          {
            "OAuth2ClientCredentials": [
              "all:read"
            ]
          },
          {
            "OAuth2ClientCredentials": [
              "all:write"
            ]
          },
          {
            "CustomerAPIToken": []
          }
        ],
        "summary": "Show form schema",
        "tags": [
          "Countries"
        ]
      }
    }
  },
  "security": [
    {
      "OAuth2": []
    }
  ],
  "servers": [
    {
      "url": "https://gateway.remote.com/",
      "variables": {}
    },
    {
      "url": "https://gateway.remote-sandbox.com/",
      "variables": {}
    }
  ]
}
````