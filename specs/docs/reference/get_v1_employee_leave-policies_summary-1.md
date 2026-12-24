---
updatedAt: 2026-12-23T14:46:24.000Z
agentTools:
  projectIndex: https://developer.remote.com/llms.txt
---

# List Employee Leave Policies Summary

List the leave policies summary (balances and entitlements) for the current employee

## Authentication

This endpoint accepts any one of the following token types:

- **Employee-scoped access token** (`OAuth2Assertion`) — obtained through the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. See [OAuth Assertion](https://developer.remote.com/docs/authorization-method-oauth-assertion).
- **Company-scoped access token** (`OAuth2AuthorizationCode`) — obtained by the employee through the Authorization Code flow or the Refresh Token flow. See [Authentication for partners](https://developer.remote.com/docs/authentication-for-partners).

## Scopes

Any one of the scopes in a token type's row is enough. `all:read` and `all:write` work too.

| Token type | Category | Read only Scope | Write only Scope (read access implicit) |
|---|---|---|---|
| Employee-scoped access token | Manage timeoffs (`time_and_attendance`) | View timeoffs (`timeoff:read`) | Manage timeoffs (`timeoff:write`) |
| Company-scoped access token | Manage timeoffs (`time_and_attendance`) | View timeoffs (`timeoff:read`) | Manage timeoffs (`timeoff:write`) |

# OpenAPI definition

```json
{
  "components": {
    "schemas": {
      "UnlimitedDaysandHoursResponse": {
        "additionalProperties": false,
        "example": {
          "type": "unlimited"
        },
        "properties": {
          "type": {
            "enum": [
              "unlimited"
            ],
            "type": "string"
          }
        },
        "required": [
          "type"
        ],
        "title": "UnlimitedDaysandHoursResponse",
        "type": "object"
      },
      "LimitedDaysandHoursResponse": {
        "additionalProperties": false,
        "description": "A limited amount of leave. Read `unit`, `value` and `breakdown`: they are counted in the unit the policy counts leave in, and need no conversion. `days` and `hours` are the legacy pair, encoded with an 8-hour day for clients that have not moved yet; do not sum or show them for new work.",
        "example": {
          "breakdown": {
            "days": 1.38
          },
          "days": 1,
          "hours": 3,
          "type": "limited",
          "unit": "days",
          "value": 1.38
        },
        "properties": {
          "breakdown": {
            "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
            "oneOf": [
              {
                "additionalProperties": false,
                "example": {
                  "days": 1.38
                },
                "properties": {
                  "days": {
                    "type": "number"
                  }
                },
                "required": [
                  "days"
                ],
                "title": "DaysBreakdown",
                "type": "object"
              },
              {
                "additionalProperties": false,
                "example": {
                  "hours": 36,
                  "minutes": 24
                },
                "properties": {
                  "hours": {
                    "type": "integer"
                  },
                  "minutes": {
                    "type": "integer"
                  }
                },
                "required": [
                  "hours",
                  "minutes"
                ],
                "title": "HoursBreakdown",
                "type": "object"
              }
            ]
          },
          "days": {
            "deprecated": true,
            "description": "Legacy. Whole days of an 8-hour day.",
            "nullable": false,
            "type": "integer"
          },
          "hours": {
            "deprecated": true,
            "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
            "nullable": false,
            "type": "integer"
          },
          "type": {
            "enum": [
              "limited"
            ],
            "type": "string"
          },
          "unit": {
            "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
            "enum": [
              "days",
              "hours"
            ],
            "example": "days",
            "nullable": false,
            "type": "string"
          },
          "value": {
            "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
            "type": "number"
          }
        },
        "required": [
          "type",
          "days",
          "hours"
        ],
        "title": "LimitedDaysandHoursResponse",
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
      "ListLeavePoliciesSummaryResponse": {
        "description": "Response schema for listing leave policies summary",
        "example": {
          "data": [
            {
              "annual_balance": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "annual_entitlement": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "balance": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "booked": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "current_entitlement": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "leave_policy": {
                "description": "Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque.",
                "leave_policy_variant_id": "123e4567-e89b-12d3-a456-426614174000",
                "leave_type": "sick_leave",
                "name": "Self-Care",
                "unit": "days"
              },
              "pending_approval": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "taken": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "upcoming_approved": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "upcoming_requested": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "used": {
                "breakdown": {
                  "days": 1.38
                },
                "days": 1,
                "hours": 3,
                "type": "limited",
                "unit": "days",
                "value": 1.38
              },
              "working_hours_per_day": 8
            }
          ]
        },
        "properties": {
          "data": {
            "items": {
              "$ref": "#/components/schemas/LeavePolicySummary"
            },
            "type": "array"
          }
        },
        "required": [
          "data"
        ],
        "title": "ListLeavePoliciesSummaryResponse",
        "type": "object"
      },
      "ResponseTimeoffType": {
        "description": "The type of leave a time off record or leave policy represents.\n\nResponses may return any of these values. The set is a superset of the values\naccepted when creating a time off record (see `TimeoffType`): employments on the newer leave-type model can hold leave types that are not bookable by name.\n",
        "enum": [
          "time_off",
          "sick_leave",
          "public_holiday",
          "unpaid_leave",
          "extended_leave",
          "in_lieu_time",
          "maternity_leave",
          "paternity_leave",
          "parental_leave",
          "bereavement",
          "military_leave",
          "other",
          "paid_time_off",
          "custom_company_leave",
          "rtt",
          "casual_leave",
          "rol",
          "ex_festivita",
          "civic_duty",
          "adoption",
          "caregiver",
          "transfer",
          "exam",
          "monkhood",
          "marriage",
          "sterilization",
          "celebration",
          "blood_donation",
          "health_day",
          "special",
          "career",
          "study",
          "voluntary",
          "adv",
          "public_duties",
          "force_majeure",
          "medical_visits",
          "marriage_child",
          "breastfeeding",
          "maternity_paid",
          "maternity_unpaid",
          "paternity_paid",
          "paternity_unpaid",
          "pregnancy_leave",
          "business_trip_eu",
          "business_trip_non_eu",
          "training",
          "sustainable_employability",
          "neonatal_care_leave",
          "parental_bereavement_leave",
          "shared_parental_leave",
          "bereaved_partners_paternity_leave"
        ],
        "example": "sick_leave",
        "title": "ResponseTimeoffType",
        "type": "string"
      },
      "LeavePolicySummary": {
        "additionalProperties": false,
        "description": "Leave Policy Summary",
        "example": {
          "annual_balance": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "annual_entitlement": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "balance": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "booked": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "current_entitlement": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "leave_policy": {
            "description": "Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque.",
            "leave_policy_variant_id": "123e4567-e89b-12d3-a456-426614174000",
            "leave_type": "sick_leave",
            "name": "Self-Care",
            "unit": "days"
          },
          "pending_approval": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "taken": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "upcoming_approved": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "upcoming_requested": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "used": {
            "breakdown": {
              "days": 1.38
            },
            "days": 1,
            "hours": 3,
            "type": "limited",
            "unit": "days",
            "value": 1.38
          },
          "working_hours_per_day": 8
        },
        "properties": {
          "annual_balance": {
            "anyOf": [
              {
                "$ref": "#/components/schemas/UnlimitedDaysandHoursResponse"
              },
              {
                "$ref": "#/components/schemas/LimitedDaysandHoursResponse"
              }
            ],
            "description": "The annual balance represents the balance for the current entitlement period.\nUnlike the regular balance, it does not account for accrued value and only considers the annual entitlement as the basis for calculations.\n"
          },
          "annual_entitlement": {
            "anyOf": [
              {
                "$ref": "#/components/schemas/UnlimitedDaysandHoursResponse"
              },
              {
                "$ref": "#/components/schemas/LimitedDaysandHoursResponse"
              }
            ],
            "description": "The annual entitlement represents what an employee is entitled to in the current entitlement period.\nIt does not account for any accrued value.\n"
          },
          "balance": {
            "anyOf": [
              {
                "$ref": "#/components/schemas/UnlimitedDaysandHoursResponse"
              },
              {
                "$ref": "#/components/schemas/LimitedDaysandHoursResponse"
              }
            ],
            "description": "The balance is the entitlement minus the taken timeoff (i.e 10 entitlement - 3 taken = 7 balance)"
          },
          "booked": {
            "additionalProperties": false,
            "description": "Includes all upcoming requested time off.",
            "example": {
              "breakdown": {
                "days": 1.38
              },
              "days": 1,
              "hours": 3,
              "type": "limited",
              "unit": "days",
              "value": 1.38
            },
            "properties": {
              "breakdown": {
                "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
                "oneOf": [
                  {
                    "additionalProperties": false,
                    "example": {
                      "days": 1.38
                    },
                    "properties": {
                      "days": {
                        "type": "number"
                      }
                    },
                    "required": [
                      "days"
                    ],
                    "title": "DaysBreakdown",
                    "type": "object"
                  },
                  {
                    "additionalProperties": false,
                    "example": {
                      "hours": 36,
                      "minutes": 24
                    },
                    "properties": {
                      "hours": {
                        "type": "integer"
                      },
                      "minutes": {
                        "type": "integer"
                      }
                    },
                    "required": [
                      "hours",
                      "minutes"
                    ],
                    "title": "HoursBreakdown",
                    "type": "object"
                  }
                ]
              },
              "days": {
                "deprecated": true,
                "description": "Legacy. Whole days of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "hours": {
                "deprecated": true,
                "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "type": {
                "enum": [
                  "limited"
                ],
                "type": "string"
              },
              "unit": {
                "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
                "enum": [
                  "days",
                  "hours"
                ],
                "example": "days",
                "nullable": false,
                "type": "string"
              },
              "value": {
                "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
                "type": "number"
              }
            },
            "required": [
              "type",
              "days",
              "hours"
            ],
            "title": "LeavePolicySummaryBooked",
            "type": "object"
          },
          "current_entitlement": {
            "anyOf": [
              {
                "$ref": "#/components/schemas/UnlimitedDaysandHoursResponse"
              },
              {
                "$ref": "#/components/schemas/LimitedDaysandHoursResponse"
              }
            ],
            "description": "The current entitlement is the accrued time entitled for the employee plus any other extra entitlements (such as carryover)."
          },
          "leave_policy": {
            "$ref": "#/components/schemas/EmployeeLeavePolicy"
          },
          "pending_approval": {
            "additionalProperties": false,
            "description": "Includes requested timeoffs (not approved) in the past or in the future.",
            "example": {
              "breakdown": {
                "days": 1.38
              },
              "days": 1,
              "hours": 3,
              "type": "limited",
              "unit": "days",
              "value": 1.38
            },
            "properties": {
              "breakdown": {
                "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
                "oneOf": [
                  {
                    "additionalProperties": false,
                    "example": {
                      "days": 1.38
                    },
                    "properties": {
                      "days": {
                        "type": "number"
                      }
                    },
                    "required": [
                      "days"
                    ],
                    "title": "DaysBreakdown",
                    "type": "object"
                  },
                  {
                    "additionalProperties": false,
                    "example": {
                      "hours": 36,
                      "minutes": 24
                    },
                    "properties": {
                      "hours": {
                        "type": "integer"
                      },
                      "minutes": {
                        "type": "integer"
                      }
                    },
                    "required": [
                      "hours",
                      "minutes"
                    ],
                    "title": "HoursBreakdown",
                    "type": "object"
                  }
                ]
              },
              "days": {
                "deprecated": true,
                "description": "Legacy. Whole days of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "hours": {
                "deprecated": true,
                "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "type": {
                "enum": [
                  "limited"
                ],
                "type": "string"
              },
              "unit": {
                "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
                "enum": [
                  "days",
                  "hours"
                ],
                "example": "days",
                "nullable": false,
                "type": "string"
              },
              "value": {
                "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
                "type": "number"
              }
            },
            "required": [
              "type",
              "days",
              "hours"
            ],
            "title": "LeavePolicySummaryPendingApproval",
            "type": "object"
          },
          "taken": {
            "additionalProperties": false,
            "description": "Includes all time off (past and future, pending or approved).",
            "example": {
              "breakdown": {
                "days": 1.38
              },
              "days": 1,
              "hours": 3,
              "type": "limited",
              "unit": "days",
              "value": 1.38
            },
            "properties": {
              "breakdown": {
                "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
                "oneOf": [
                  {
                    "additionalProperties": false,
                    "example": {
                      "days": 1.38
                    },
                    "properties": {
                      "days": {
                        "type": "number"
                      }
                    },
                    "required": [
                      "days"
                    ],
                    "title": "DaysBreakdown",
                    "type": "object"
                  },
                  {
                    "additionalProperties": false,
                    "example": {
                      "hours": 36,
                      "minutes": 24
                    },
                    "properties": {
                      "hours": {
                        "type": "integer"
                      },
                      "minutes": {
                        "type": "integer"
                      }
                    },
                    "required": [
                      "hours",
                      "minutes"
                    ],
                    "title": "HoursBreakdown",
                    "type": "object"
                  }
                ]
              },
              "days": {
                "deprecated": true,
                "description": "Legacy. Whole days of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "hours": {
                "deprecated": true,
                "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "type": {
                "enum": [
                  "limited"
                ],
                "type": "string"
              },
              "unit": {
                "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
                "enum": [
                  "days",
                  "hours"
                ],
                "example": "days",
                "nullable": false,
                "type": "string"
              },
              "value": {
                "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
                "type": "number"
              }
            },
            "required": [
              "type",
              "days",
              "hours"
            ],
            "title": "LeavePolicySummaryTaken",
            "type": "object"
          },
          "upcoming_approved": {
            "additionalProperties": false,
            "description": "Includes all upcoming approved time off.",
            "example": {
              "breakdown": {
                "days": 1.38
              },
              "days": 1,
              "hours": 3,
              "type": "limited",
              "unit": "days",
              "value": 1.38
            },
            "properties": {
              "breakdown": {
                "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
                "oneOf": [
                  {
                    "additionalProperties": false,
                    "example": {
                      "days": 1.38
                    },
                    "properties": {
                      "days": {
                        "type": "number"
                      }
                    },
                    "required": [
                      "days"
                    ],
                    "title": "DaysBreakdown",
                    "type": "object"
                  },
                  {
                    "additionalProperties": false,
                    "example": {
                      "hours": 36,
                      "minutes": 24
                    },
                    "properties": {
                      "hours": {
                        "type": "integer"
                      },
                      "minutes": {
                        "type": "integer"
                      }
                    },
                    "required": [
                      "hours",
                      "minutes"
                    ],
                    "title": "HoursBreakdown",
                    "type": "object"
                  }
                ]
              },
              "days": {
                "deprecated": true,
                "description": "Legacy. Whole days of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "hours": {
                "deprecated": true,
                "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "type": {
                "enum": [
                  "limited"
                ],
                "type": "string"
              },
              "unit": {
                "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
                "enum": [
                  "days",
                  "hours"
                ],
                "example": "days",
                "nullable": false,
                "type": "string"
              },
              "value": {
                "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
                "type": "number"
              }
            },
            "required": [
              "type",
              "days",
              "hours"
            ],
            "title": "LeavePolicySummaryUpcomingApproved",
            "type": "object"
          },
          "upcoming_requested": {
            "additionalProperties": false,
            "description": "Includes all upcoming requested time off.",
            "example": {
              "breakdown": {
                "days": 1.38
              },
              "days": 1,
              "hours": 3,
              "type": "limited",
              "unit": "days",
              "value": 1.38
            },
            "properties": {
              "breakdown": {
                "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
                "oneOf": [
                  {
                    "additionalProperties": false,
                    "example": {
                      "days": 1.38
                    },
                    "properties": {
                      "days": {
                        "type": "number"
                      }
                    },
                    "required": [
                      "days"
                    ],
                    "title": "DaysBreakdown",
                    "type": "object"
                  },
                  {
                    "additionalProperties": false,
                    "example": {
                      "hours": 36,
                      "minutes": 24
                    },
                    "properties": {
                      "hours": {
                        "type": "integer"
                      },
                      "minutes": {
                        "type": "integer"
                      }
                    },
                    "required": [
                      "hours",
                      "minutes"
                    ],
                    "title": "HoursBreakdown",
                    "type": "object"
                  }
                ]
              },
              "days": {
                "deprecated": true,
                "description": "Legacy. Whole days of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "hours": {
                "deprecated": true,
                "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "type": {
                "enum": [
                  "limited"
                ],
                "type": "string"
              },
              "unit": {
                "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
                "enum": [
                  "days",
                  "hours"
                ],
                "example": "days",
                "nullable": false,
                "type": "string"
              },
              "value": {
                "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
                "type": "number"
              }
            },
            "required": [
              "type",
              "days",
              "hours"
            ],
            "title": "LeavePolicySummaryUpcomingRequested",
            "type": "object"
          },
          "used": {
            "additionalProperties": false,
            "description": "Includes only approved time off in the past.",
            "example": {
              "breakdown": {
                "days": 1.38
              },
              "days": 1,
              "hours": 3,
              "type": "limited",
              "unit": "days",
              "value": 1.38
            },
            "properties": {
              "breakdown": {
                "description": "The same amount split for display. On a days policy only `days` (the same fraction as `value`), because a day has no fixed length in hours. On an hours policy `hours` and the remaining `minutes`.",
                "oneOf": [
                  {
                    "additionalProperties": false,
                    "example": {
                      "days": 1.38
                    },
                    "properties": {
                      "days": {
                        "type": "number"
                      }
                    },
                    "required": [
                      "days"
                    ],
                    "title": "DaysBreakdown",
                    "type": "object"
                  },
                  {
                    "additionalProperties": false,
                    "example": {
                      "hours": 36,
                      "minutes": 24
                    },
                    "properties": {
                      "hours": {
                        "type": "integer"
                      },
                      "minutes": {
                        "type": "integer"
                      }
                    },
                    "required": [
                      "hours",
                      "minutes"
                    ],
                    "title": "HoursBreakdown",
                    "type": "object"
                  }
                ]
              },
              "days": {
                "deprecated": true,
                "description": "Legacy. Whole days of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "hours": {
                "deprecated": true,
                "description": "Legacy. Hours left over after `days`, of an 8-hour day.",
                "nullable": false,
                "type": "integer"
              },
              "type": {
                "enum": [
                  "limited"
                ],
                "type": "string"
              },
              "unit": {
                "description": "The unit the leave policy counts leave in. `value` and `breakdown` are in this unit.",
                "enum": [
                  "days",
                  "hours"
                ],
                "example": "days",
                "nullable": false,
                "type": "string"
              },
              "value": {
                "description": "The amount as a decimal in `unit`, rounded to two decimals: day fractions on a days policy, hours on an hours policy. Show it as is. Do not add rounded values up: use the totals Tiger returns.",
                "type": "number"
              }
            },
            "required": [
              "type",
              "days",
              "hours"
            ],
            "title": "LeavePolicySummaryUsed",
            "type": "object"
          },
          "working_hours_per_day": {
            "type": "integer"
          }
        },
        "required": [
          "leave_policy",
          "annual_entitlement",
          "annual_balance",
          "current_entitlement",
          "balance",
          "upcoming_approved",
          "upcoming_requested",
          "pending_approval",
          "taken",
          "used",
          "booked",
          "working_hours_per_day"
        ],
        "title": "LeavePolicySummary",
        "type": "object"
      },
      "EmployeeLeavePolicy": {
        "additionalProperties": false,
        "description": "Leave Policy abstraction representation for the employee",
        "example": {
          "description": "Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque.",
          "leave_policy_variant_id": "123e4567-e89b-12d3-a456-426614174000",
          "leave_type": "sick_leave",
          "name": "Self-Care",
          "unit": "days"
        },
        "properties": {
          "description": {
            "nullable": true,
            "type": "string"
          },
          "leave_policy_variant_id": {
            "anyOf": [
              {
                "example": "123e4567-e89b-12d3-a456-426614174000",
                "format": "uuid",
                "type": "string"
              },
              {
                "description": "The type of leave a time off record or leave policy represents.\n\nResponses may return any of these values. The set is a superset of the values\naccepted when creating a time off record (see `TimeoffType`): employments on the newer leave-type model can hold leave types that are not bookable by name.\n",
                "enum": [
                  "time_off",
                  "sick_leave",
                  "public_holiday",
                  "unpaid_leave",
                  "extended_leave",
                  "in_lieu_time",
                  "maternity_leave",
                  "paternity_leave",
                  "parental_leave",
                  "bereavement",
                  "military_leave",
                  "other",
                  "paid_time_off",
                  "custom_company_leave",
                  "rtt",
                  "casual_leave",
                  "rol",
                  "ex_festivita",
                  "civic_duty",
                  "adoption",
                  "caregiver",
                  "transfer",
                  "exam",
                  "monkhood",
                  "marriage",
                  "sterilization",
                  "celebration",
                  "blood_donation",
                  "health_day",
                  "special",
                  "career",
                  "study",
                  "voluntary",
                  "adv",
                  "public_duties",
                  "force_majeure",
                  "medical_visits",
                  "marriage_child",
                  "breastfeeding",
                  "maternity_paid",
                  "maternity_unpaid",
                  "paternity_paid",
                  "paternity_unpaid",
                  "pregnancy_leave",
                  "business_trip_eu",
                  "business_trip_non_eu",
                  "training",
                  "sustainable_employability",
                  "neonatal_care_leave",
                  "parental_bereavement_leave",
                  "shared_parental_leave",
                  "bereaved_partners_paternity_leave"
                ],
                "example": "sick_leave",
                "title": "ResponseTimeoffType",
                "type": "string"
              }
            ],
            "description": "The ID of the leave policy variant"
          },
          "leave_type": {
            "$ref": "#/components/schemas/ResponseTimeoffType"
          },
          "name": {
            "nullable": false,
            "type": "string"
          },
          "unit": {
            "enum": [
              "days",
              "hours",
              "unlimited"
            ],
            "type": "string"
          }
        },
        "required": [
          "name",
          "description",
          "unit",
          "leave_type",
          "leave_policy_variant_id"
        ],
        "title": "EmployeeLeavePolicy",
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
      }
    },
    "securitySchemes": {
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
      "OAuth2Assertion": {
        "description": "Authenticate as the employee using the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant in the OAuth2 protocol,\nwith an assertion whose subject is `urn:remote-api:employee:employment:<employment_id>`.\n\nUser-scoped tokens are rejected with `401 Unauthorized` if any login on the authorizing user's account is blocked.\n\nOpenAPI has no flow type for this grant, so it is declared as a client credentials flow. Request the token\nfrom the token URL with this grant type and a signed assertion, not with `client_credentials`.\n\nRemote must allow the integration to act on behalf of users, and the integration must manage the employee's company.\nRemote can also limit an integration to grants that carry a user's consent, such as the Authorization Code flow;\nthis grant is then refused.\n\nThe same grant also issues company-manager tokens: see `OAuth2CompanyManagerAssertion`.\n",
        "flows": {
          "clientCredentials": {
            "scopes": {
              "address:read": "View addresses: Read employee residential address",
              "address:write": "Manage addresses: Create and update employee residential address",
              "all:read": "Read only: List and retrieve information about all resources",
              "all:write": "Full Access: Grant access to all scopes based on your current role permissions",
              "bank_account:read": "View bank accounts: Read employee bank account details",
              "bank_account:write": "Manage bank accounts: Create and update employee bank account details",
              "document:read": "View documents: Read and list documents",
              "document:write": "Manage documents: Write and update documents",
              "emergency_contact:read": "View emergency contacts: Read employee emergency contact",
              "emergency_contact:write": "Manage emergency contacts: Create and update employee emergency contact",
              "employment_documents": "Manage employment documents: Manage employment documents",
              "employment_payments": "Manage expenses: Manage expenses and incentives",
              "employments": "Manage employments: Create and manage employments",
              "expense:read": "View expenses: List and read expenses",
              "incentive:read": "View incentives: List incentives and recurring incentives",
              "payroll": "Manage payroll runs: Manage payroll runs and calendars",
              "payslip:read": "View payslips: List and show employee's payslip",
              "personal_detail:read": "View personal details: Read employee personal information",
              "personal_detail:write": "Manage personal details: Submit or update employee personal information (DOB, national ID, tax forms, etc.)",
              "time_and_attendance": "Manage timeoffs: Manage timeoffs, leave-policies and timesheets",
              "timeoff:read": "View timeoffs: Read and list timeoffs",
              "timeoff:write": "Manage timeoffs: Create, update and cancel timeoffs",
              "timesheet:read": "View timesheets: Read timesheets"
            },
            "tokenUrl": "/auth/oauth2/token",
            "x-grantType": "urn:ietf:params:oauth:grant-type:jwt-bearer"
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
      }
    }
  },
  "info": {
    "title": "Employee Actions",
    "version": "2.0.0"
  },
  "openapi": "3.1.0",
  "paths": {
    "/v1/employee/leave-policies/summary": {
      "get": {
        "callbacks": {},
        "deprecated": false,
        "description": "List the leave policies summary (balances and entitlements) for the current employee\n\n## Authentication\n\nThis endpoint accepts any one of the following token types:\n\n- **Employee-scoped access token** (`OAuth2Assertion`) — obtained through the `urn:ietf:params:oauth:grant-type:jwt-bearer` grant. See [OAuth Assertion](https://developer.remote.com/docs/authorization-method-oauth-assertion).\n- **Company-scoped access token** (`OAuth2AuthorizationCode`) — obtained by the employee through the Authorization Code flow or the Refresh Token flow. See [Authentication for partners](https://developer.remote.com/docs/authentication-for-partners).\n\n## Scopes\n\nAny one of the scopes in a token type's row is enough. `all:read` and `all:write` work too.\n\n| Token type | Category | Read only Scope | Write only Scope (read access implicit) |\n|---|---|---|---|\n| Employee-scoped access token | Manage timeoffs (`time_and_attendance`) | View timeoffs (`timeoff:read`) | Manage timeoffs (`timeoff:write`) |\n| Company-scoped access token | Manage timeoffs (`time_and_attendance`) | View timeoffs (`timeoff:read`) | Manage timeoffs (`timeoff:write`) |",
        "operationId": "get_v1_employee_leave-policies_summary",
        "parameters": [],
        "responses": {
          "200": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/ListLeavePoliciesSummaryResponse"
                }
              }
            },
            "description": "Success"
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
          "404": {
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/NotFoundResponse"
                }
              }
            },
            "description": "Not Found"
          }
        },
        "security": [
          {
            "OAuth2Assertion": [
              "timeoff:read"
            ]
          },
          {
            "OAuth2Assertion": [
              "all:read"
            ]
          },
          {
            "OAuth2Assertion": [
              "all:write"
            ]
          },
          {
            "OAuth2AuthorizationCode": [
              "https://gateway.remote.com/employment.manage"
            ]
          },
          {
            "OAuth2AuthorizationCode": [
              "timeoff:read"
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
          }
        ],
        "summary": "List Employee Leave Policies Summary",
        "tags": [
          "Employee Leave Policies"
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
```