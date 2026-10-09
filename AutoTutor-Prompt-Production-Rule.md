# AutoTutor Prompt Production Rule

```json
{
  "id": "dialogue.scaffold.expectation.pump-no-progress",
  "module": "dialogue.instructional-control",
  "salience": 60,
  "when": [
    {
      "factType": "interface-event",
      "slots": {
        "eventType": {
          "type": "literal",
          "value": "response-submitted"
        },
        "eventId": {
          "type": "bind",
          "variable": "snapshotId"
        },
        "pageKey": {
          "type": "bind",
          "variable": "pageKey"
        }
      }
    },
    {
      "factType": "instructional.assessmentSnapshot",
      "slots": {
        "snapshotId": {
          "type": "bound",
          "variable": "snapshotId"
        }
      }
    },
    {
      "factType": "controller.completionState",
      "slots": {
        "completed": {
          "type": "literal",
          "value": false
        }
      }
    },
    {
      "factType": "instructional.activeCycle",
      "slots": {
        "cycleId": {
          "type": "bind",
          "variable": "cycleId"
        },
        "targetKind": {
          "type": "literal",
          "value": "expectation"
        },
        "targetId": {
          "type": "bind",
          "variable": "targetId"
        },
        "targetKey": {
          "type": "bind",
          "variable": "targetKey"
        },
        "stage": {
          "type": "literal",
          "value": "PUMP"
        },
        "startedAtTurn": {
          "type": "bind",
          "variable": "startedAtTurn"
        },
        "cycleTurnCount": {
          "type": "bind",
          "variable": "cycleTurnCount"
        },
        "status": {
          "type": "literal",
          "value": "active"
        }
      }
    },
    {
      "factType": "instructional.candidate",
      "slots": {
        "snapshotId": {
          "type": "bound",
          "variable": "snapshotId"
        },
        "targetKind": {
          "type": "literal",
          "value": "expectation"
        },
        "targetId": {
          "type": "bound",
          "variable": "targetId"
        },
        "targetKey": {
          "type": "bound",
          "variable": "targetKey"
        },
        "currentValue": {
          "type": "bind",
          "variable": "currentValue"
        },
        "eligible": {
          "type": "literal",
          "value": true
        }
      }
    },
    {
      "factType": "instructional.progress",
      "slots": {
        "snapshotId": {
          "type": "bound",
          "variable": "snapshotId"
        },
        "cycleId": {
          "type": "bound",
          "variable": "cycleId"
        },
        "targetKey": {
          "type": "bound",
          "variable": "targetKey"
        },
        "meaningfulGain": {
          "type": "literal",
          "value": false
        },
        "goalReached": {
          "type": "literal",
          "value": false
        }
      }
    },
    {
      "type": "not",
      "pattern": {
        "factType": "instructional.candidate",
        "slots": {
          "snapshotId": {
            "type": "bound",
            "variable": "snapshotId"
          },
          "targetKind": {
            "type": "literal",
            "value": "misconception"
          },
          "eligible": {
            "type": "literal",
            "value": true
          }
        }
      }
    },
    {
      "type": "not",
      "pattern": {
        "factType": "instructional.decision",
        "slots": {
          "snapshotId": {
            "type": "bound",
            "variable": "snapshotId"
          }
        }
      }
    }
  ],
  "then": [
    {
      "type": "assert-fact",
      "persist": true,
      "identitySlots": [
        "snapshotId"
      ],
      "fact": {
        "factType": "instructional.decision",
        "slots": {
          "snapshotId": {
            "type": "variable",
            "name": "snapshotId"
          },
          "targetKind": {
            "type": "literal",
            "value": "expectation"
          },
          "targetId": {
            "type": "variable",
            "name": "targetId"
          },
          "targetKey": {
            "type": "variable",
            "name": "targetKey"
          },
          "action": {
            "type": "literal",
            "value": "prompt"
          },
          "transition": {
            "type": "literal",
            "value": "advance"
          },
          "sourceRuleId": {
            "type": "literal",
            "value": "dialogue.scaffold.expectation.pump-no-progress"
          },
          "reason": {
            "type": "literal",
            "value": "insufficient-gain"
          }
        }
      }
    },
    {
      "type": "assert-fact",
      "persist": true,
      "identitySlots": [],
      "fact": {
        "factType": "controller.selectedAction",
        "slots": {
          "targetType": {
            "type": "literal",
            "value": "expectation"
          },
          "targetId": {
            "type": "variable",
            "name": "targetId"
          },
          "targetKey": {
            "type": "variable",
            "name": "targetKey"
          },
          "action": {
            "type": "literal",
            "value": "prompt"
          },
          "sourceRuleId": {
            "type": "literal",
            "value": "dialogue.scaffold.expectation.pump-no-progress"
          },
          "snapshotId": {
            "type": "variable",
            "name": "snapshotId"
          }
        }
      }
    },
    {
      "type": "assert-fact",
      "persist": true,
      "identitySlots": [],
      "fact": {
        "factType": "instructional.activeCycle",
        "slots": {
          "cycleId": {
            "type": "variable",
            "name": "cycleId"
          },
          "targetKind": {
            "type": "literal",
            "value": "expectation"
          },
          "targetId": {
            "type": "variable",
            "name": "targetId"
          },
          "targetKey": {
            "type": "variable",
            "name": "targetKey"
          },
          "stage": {
            "type": "literal",
            "value": "PROMPT"
          },
          "priorValue": {
            "type": "variable",
            "name": "currentValue"
          },
          "startedAtTurn": {
            "type": "variable",
            "name": "startedAtTurn"
          },
          "cycleTurnCount": {
            "type": "function",
            "name": "add",
            "args": [
              {
                "type": "variable",
                "name": "cycleTurnCount"
              },
              {
                "type": "literal",
                "value": 1
              }
            ]
          },
          "status": {
            "type": "literal",
            "value": "active"
          }
        }
      }
    },
    {
      "type": "invoke-action",
      "actionId": "autotutor.generate-move"
    }
  ]
}
```
