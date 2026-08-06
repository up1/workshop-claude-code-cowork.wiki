# Workshop with [TokenSave](https://tokensave.dev/)

## Install to AI Agent
```
$tokensave install

$tokensave doctor
```

## Indexing your project
```
$cd your-project
$tokensave init
```

## Update index
```
$tokensave sync
$tokensave sync --force
```

## Setting
```
{
  "permissions": {
    "deny": [
      "mcp__claude*",
      "Agent",
      "Monitor",
      "EnterWorktree",
      "EnterPlanMode",
      "ExitPlanMode",
      "DesignSync",
      "NotebookEdit",
      "SendMessage",
      "PushNotification",
      "RemoteTrigger",
      "ReportFindings",
      "ScheduleWakeup",
      "AskUserQuestion",
      "CronCreate",
      "CronDelete",
      "CronList"
    ]
  },
  "disableClaudeAiConnectors": true,
  "disableBundledSkills": true,
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Agent|Grep|Bash",
        "hooks": [
          {
            "type": "command",
            "command": "/opt/homebrew/bin/tokensave",
            "args": [
              "hook-pre-tool-use"
            ]
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/opt/homebrew/bin/tokensave",
            "args": [
              "hook-prompt-submit"
            ]
          }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/opt/homebrew/bin/tokensave",
            "args": [
              "hook-stop"
            ]
          }
        ]
      }
    ]
  },
  "disableRemoteControl": true,
  "disableWorkflows": true,
  "disableArtifact": true,
  "statusLine": {
    "type": "command",
    "command": "sh /Users/somkiatpuisungnoen/.tamaclaude/statusline.sh",
    "refreshInterval": 10
  },
  "theme": "dark",
  "switchModelsOnFlag": true,
  "enabledPlugins": {
    "typescript-lsp@claude-plugins-official": true
  }
}

```