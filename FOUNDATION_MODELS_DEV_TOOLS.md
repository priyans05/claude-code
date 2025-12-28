# Foundation Models Developer Tools - Project Context

## Overview

This document outlines a macOS developer tool built with Apple's Foundation Models framework (iOS 26 / macOS 26+). The tool provides AI-powered assistance for small, focused engineering tasks that run **entirely on-device**.

## Why Foundation Models?

| Advantage | Benefit for Engineers |
|-----------|----------------------|
| **On-device** | No API calls, instant response |
| **Private** | Code never leaves your machine |
| **Free** | No per-token costs |
| **Offline** | Works anywhere - planes, cafes, no internet |
| **Fast** | No network latency |

## Constraints to Design Around

| Constraint | Value | Implication |
|------------|-------|-------------|
| Model size | ~3B parameters | Simpler reasoning than cloud models |
| Context window | 4,096 tokens | ~3,000 words max input+output |
| Platform | macOS 26+, iOS 26+ | Requires Apple Silicon (M-series) |
| Availability | Apple Intelligence enabled | User must have it turned on |

## Target Use Cases

### 1. Git Commit Message Generator
- **Input**: Staged git diff
- **Output**: Conventional commit message
- **Why it works**: Diffs are typically small, focused output

### 2. Error Message Explainer
- **Input**: Compiler/runtime error message
- **Output**: Explanation, cause, fix, code example
- **Why it works**: Errors are short, explanations are bounded

### 3. Quick Documentation Generator
- **Input**: Single function or small code block
- **Output**: Formatted documentation comments
- **Why it works**: Single function fits in context

### 4. Shell Command Assistant
- **Input**: Natural language description
- **Output**: Shell command + explanation + warnings
- **Why it works**: Translation task with small I/O

### 5. Regex Builder & Explainer
- **Input**: Natural language OR existing regex
- **Output**: Regex pattern + explanation + test cases
- **Why it works**: Small, focused transformation

### 6. Code Snippet Translator
- **Input**: Code in one language (Swift/Python/JS/etc)
- **Output**: Equivalent code in target language
- **Why it works**: Single function, clear transformation

### 7. JSON/API Response Formatter
- **Input**: Raw JSON response
- **Output**: Pretty format + field documentation + Swift Codable struct
- **Why it works**: JSON payloads are usually small

### 8. Quick Code Review
- **Input**: Small code block (single function/class)
- **Output**: Issues, suggestions, severity ratings
- **Why it works**: Bounded scope

### 9. Test Case Generator
- **Input**: Function signature + implementation
- **Output**: Test cases covering edge cases
- **Why it works**: Single function, predictable output

### 10. Log Analyzer
- **Input**: Recent log lines (last 50-100 lines)
- **Output**: Errors, warnings, possible cause, suggested action
- **Why it works**: Truncated input fits context

---

## Technical Architecture

### Core Framework: FoundationModels

```swift
import FoundationModels
```

### Key Components

#### 1. LanguageModelSession
Stateful session that maintains conversation context and handles tool execution automatically.

```swift
let session = LanguageModelSession(tools: [
    CommitMessageTool(),
    ErrorExplainerTool(),
    // ... more tools
])

let response = try await session.respond(to: "Generate a commit message")
```

#### 2. @Generable Macro
Enables structured output - the model returns typed Swift structs, not raw strings.

```swift
@Generable
struct CommitMessage {
    @Guide(description: "The type: feat, fix, docs, refactor, test, chore")
    let type: CommitType

    @Guide(description: "Short scope in parentheses, e.g., (auth), (ui)")
    let scope: String?

    @Guide(description: "Imperative description under 50 chars")
    let subject: String

    @Guide(description: "Optional longer explanation")
    let body: String?
}

@Generable
enum CommitType: String {
    case feat, fix, docs, refactor, test, chore
}
```

#### 3. Tool Protocol
Define tools the model can call to fetch data or perform actions.

```swift
struct GitDiffTool: Tool {
    let name = "get_git_diff"
    let description = "Get the currently staged git diff"

    @Generable
    struct Arguments {
        // Empty - no arguments needed
    }

    func call(arguments: Arguments) async throws -> GeneratedContent {
        let process = Process()
        process.executableURL = URL(fileURLWithPath: "/usr/bin/git")
        process.arguments = ["diff", "--staged"]

        let pipe = Pipe()
        process.standardOutput = pipe
        try process.run()
        process.waitUntilExit()

        let data = pipe.fileHandleForReading.readDataToEndOfFile()
        let diff = String(data: data, encoding: .utf8) ?? ""

        return GeneratedContent(diff)
    }
}
```

#### 4. @Guide Macro
Provides hints to the model about field constraints and descriptions.

```swift
@Generable
struct CodeReviewIssue {
    @Guide(description: "Line number where the issue occurs")
    let line: Int

    @Guide(description: "How severe: nitpick, suggestion, warning, critical")
    let severity: Severity

    @Guide(description: "Clear explanation of the issue")
    let message: String

    @Guide(description: "Suggested fix if applicable")
    let suggestedFix: String?
}
```

---

## Suggested Project Structure

```
DevAssist/
├── DevAssistApp.swift              # Main app entry
├── ContentView.swift               # Main UI
├── MenuBarView.swift               # Menu bar interface
│
├── Models/
│   ├── GenerableTypes/
│   │   ├── CommitMessage.swift     # @Generable structs
│   │   ├── ErrorExplanation.swift
│   │   ├── CodeReview.swift
│   │   ├── ShellCommand.swift
│   │   ├── RegexResult.swift
│   │   └── TestSuite.swift
│   │
│   └── AgentSession.swift          # LanguageModelSession wrapper
│
├── Tools/
│   ├── GitDiffTool.swift           # Get staged diff
│   ├── ReadFileTool.swift          # Read file contents
│   ├── RunCommandTool.swift        # Execute shell commands
│   └── ClipboardTool.swift         # Access clipboard
│
├── Features/
│   ├── CommitMessageFeature/
│   │   ├── CommitMessageView.swift
│   │   └── CommitMessageViewModel.swift
│   │
│   ├── ErrorExplainerFeature/
│   │   ├── ErrorExplainerView.swift
│   │   └── ErrorExplainerViewModel.swift
│   │
│   ├── DocGeneratorFeature/
│   │   └── ...
│   │
│   └── ShellAssistantFeature/
│       └── ...
│
├── Services/
│   ├── GitService.swift            # Git operations
│   ├── ClipboardService.swift      # System clipboard
│   └── FileService.swift           # File system access
│
└── Utilities/
    ├── ShellExecutor.swift         # Run shell commands
    └── TokenEstimator.swift        # Estimate token count
```

---

## Implementation Examples

### Example 1: Commit Message Generator

```swift
import SwiftUI
import FoundationModels

// MARK: - Generable Types

@Generable
enum CommitType: String, CaseIterable {
    case feat     // New feature
    case fix      // Bug fix
    case docs     // Documentation
    case refactor // Code refactoring
    case test     // Tests
    case chore    // Maintenance
}

@Generable
struct CommitMessage {
    @Guide(description: "Commit type following conventional commits")
    let type: CommitType

    @Guide(description: "Scope of change in parentheses, e.g., auth, api, ui")
    let scope: String?

    @Guide(description: "Short imperative description, max 50 characters")
    let subject: String

    @Guide(description: "Detailed explanation if needed")
    let body: String?
}

// MARK: - Tool

struct GitDiffTool: Tool {
    let name = "get_staged_diff"
    let description = "Retrieves the currently staged git diff for commit"

    @Generable struct Arguments {}

    func call(arguments: Arguments) async throws -> GeneratedContent {
        let diff = try shellOutput("git diff --staged")
        return GeneratedContent(diff)
    }
}

// MARK: - View Model

@MainActor
class CommitMessageViewModel: ObservableObject {
    @Published var generatedMessage: CommitMessage?
    @Published var isLoading = false
    @Published var error: String?

    private let session = LanguageModelSession(tools: [GitDiffTool()])

    func generateCommitMessage() async {
        isLoading = true
        error = nil

        do {
            let prompt = """
            Look at the staged git diff and generate a conventional commit message.
            Follow the conventional commits specification.
            Be concise but descriptive.
            """

            generatedMessage = try await session.respond(
                to: prompt,
                generating: CommitMessage.self
            )
        } catch {
            self.error = error.localizedDescription
        }

        isLoading = false
    }
}

// MARK: - View

struct CommitMessageView: View {
    @StateObject private var viewModel = CommitMessageViewModel()

    var body: some View {
        VStack(alignment: .leading, spacing: 16) {
            Button("Generate Commit Message") {
                Task { await viewModel.generateCommitMessage() }
            }
            .disabled(viewModel.isLoading)

            if viewModel.isLoading {
                ProgressView()
            }

            if let message = viewModel.generatedMessage {
                VStack(alignment: .leading, spacing: 8) {
                    Text(formattedMessage(message))
                        .font(.system(.body, design: .monospaced))
                        .textSelection(.enabled)

                    Button("Copy to Clipboard") {
                        NSPasteboard.general.setString(
                            formattedMessage(message),
                            forType: .string
                        )
                    }
                }
                .padding()
                .background(Color.secondary.opacity(0.1))
                .cornerRadius(8)
            }

            if let error = viewModel.error {
                Text(error)
                    .foregroundColor(.red)
            }
        }
        .padding()
    }

    private func formattedMessage(_ msg: CommitMessage) -> String {
        var result = "\(msg.type.rawValue)"
        if let scope = msg.scope {
            result += "(\(scope))"
        }
        result += ": \(msg.subject)"
        if let body = msg.body {
            result += "\n\n\(body)"
        }
        return result
    }
}
```

### Example 2: Error Explainer

```swift
import FoundationModels

@Generable
struct ErrorExplanation {
    @Guide(description: "One-line summary of what went wrong")
    let summary: String

    @Guide(description: "Why this error occurred")
    let cause: String

    @Guide(description: "How to fix it")
    let fix: String

    @Guide(description: "Example code showing the fix")
    let codeExample: String?

    @Guide(description: "Link to documentation if applicable")
    let documentationHint: String?
}

@MainActor
class ErrorExplainerViewModel: ObservableObject {
    @Published var errorInput = ""
    @Published var explanation: ErrorExplanation?
    @Published var isLoading = false

    private let session = LanguageModelSession()

    func explainError() async {
        guard !errorInput.isEmpty else { return }
        isLoading = true

        do {
            let prompt = """
            Explain this error message for a Swift/iOS developer:

            \(errorInput)

            Provide a clear explanation, the cause, and how to fix it.
            Include a code example if helpful.
            """

            explanation = try await session.respond(
                to: prompt,
                generating: ErrorExplanation.self
            )
        } catch {
            // Handle error
        }

        isLoading = false
    }
}
```

### Example 3: Shell Command Assistant

```swift
import FoundationModels

@Generable
struct ShellCommand {
    @Guide(description: "The shell command to execute")
    let command: String

    @Guide(description: "What this command does in plain English")
    let explanation: String

    @Guide(description: "Any potential risks or side effects")
    let warnings: String?

    @Guide(description: "Alternative commands if applicable")
    let alternatives: [String]?
}

struct ShellAssistantView: View {
    @State private var naturalLanguage = ""
    @State private var result: ShellCommand?

    private let session = LanguageModelSession()

    var body: some View {
        VStack(alignment: .leading, spacing: 16) {
            TextField("Describe what you want to do...", text: $naturalLanguage)
                .textFieldStyle(.roundedBorder)

            Button("Generate Command") {
                Task {
                    result = try? await session.respond(
                        to: "Generate a shell command for macOS: \(naturalLanguage)",
                        generating: ShellCommand.self
                    )
                }
            }

            if let cmd = result {
                GroupBox("Command") {
                    HStack {
                        Text(cmd.command)
                            .font(.system(.body, design: .monospaced))
                        Spacer()
                        Button("Copy") {
                            NSPasteboard.general.setString(cmd.command, forType: .string)
                        }
                        Button("Run") {
                            // Execute with confirmation
                        }
                    }
                }

                GroupBox("Explanation") {
                    Text(cmd.explanation)
                }

                if let warnings = cmd.warnings {
                    GroupBox("Warning") {
                        Label(warnings, systemImage: "exclamationmark.triangle")
                            .foregroundColor(.orange)
                    }
                }
            }
        }
        .padding()
    }
}
```

---

## Menu Bar App Structure

```swift
import SwiftUI

@main
struct DevAssistApp: App {
    var body: some Scene {
        MenuBarExtra("DevAssist", systemImage: "hammer.fill") {
            MenuBarView()
        }
        .menuBarExtraStyle(.window)
    }
}

struct MenuBarView: View {
    @State private var selectedFeature: Feature = .commitMessage

    enum Feature: String, CaseIterable {
        case commitMessage = "Commit Message"
        case errorExplainer = "Explain Error"
        case docGenerator = "Generate Docs"
        case shellAssistant = "Shell Helper"
        case regexBuilder = "Regex Builder"
        case codeTranslator = "Translate Code"
        case testGenerator = "Generate Tests"
        case jsonFormatter = "Format JSON"
    }

    var body: some View {
        VStack(spacing: 0) {
            // Feature picker
            Picker("Feature", selection: $selectedFeature) {
                ForEach(Feature.allCases, id: \.self) { feature in
                    Text(feature.rawValue).tag(feature)
                }
            }
            .pickerStyle(.segmented)
            .padding()

            Divider()

            // Feature content
            Group {
                switch selectedFeature {
                case .commitMessage:
                    CommitMessageView()
                case .errorExplainer:
                    ErrorExplainerView()
                case .docGenerator:
                    DocGeneratorView()
                case .shellAssistant:
                    ShellAssistantView()
                case .regexBuilder:
                    RegexBuilderView()
                case .codeTranslator:
                    CodeTranslatorView()
                case .testGenerator:
                    TestGeneratorView()
                case .jsonFormatter:
                    JSONFormatterView()
                }
            }
            .frame(width: 400, height: 300)
        }
    }
}
```

---

## Utility Helpers

### Shell Executor

```swift
import Foundation

func shellOutput(_ command: String) throws -> String {
    let process = Process()
    process.executableURL = URL(fileURLWithPath: "/bin/zsh")
    process.arguments = ["-c", command]

    let pipe = Pipe()
    process.standardOutput = pipe
    process.standardError = pipe

    try process.run()
    process.waitUntilExit()

    let data = pipe.fileHandleForReading.readDataToEndOfFile()
    return String(data: data, encoding: .utf8) ?? ""
}
```

### Token Estimator (Rough)

```swift
struct TokenEstimator {
    // Rough estimate: ~4 characters per token for English/code
    static func estimate(_ text: String) -> Int {
        return text.count / 4
    }

    static func fitsInContext(_ text: String, reserveForOutput: Int = 1000) -> Bool {
        let maxTokens = 4096
        let inputTokens = estimate(text)
        return inputTokens + reserveForOutput < maxTokens
    }

    static func truncateToFit(_ text: String, maxTokens: Int = 3000) -> String {
        let maxChars = maxTokens * 4
        if text.count <= maxChars {
            return text
        }
        return String(text.prefix(maxChars)) + "\n... (truncated)"
    }
}
```

---

## Requirements

- **macOS**: 26.0+
- **Xcode**: 26+
- **Hardware**: Apple Silicon (M1/M2/M3/M4)
- **Apple Intelligence**: Must be enabled in System Settings

---

## Limitations to Remember

1. **4,096 token limit** - Always truncate large inputs
2. **No internet access** - Model can't fetch URLs or APIs
3. **Simpler reasoning** - Don't expect complex multi-step analysis
4. **No memory between sessions** - Each session starts fresh
5. **Apple platforms only** - No Windows/Linux support

---

## Getting Started

1. Create new Xcode project (macOS App)
2. Set deployment target to macOS 26.0
3. Import `FoundationModels`
4. Enable "Menu Bar Extra" capability if building menu bar app
5. Start with one feature (recommend: Commit Message Generator)
6. Test on device with Apple Intelligence enabled

---

## References

- [Foundation Models Documentation](https://developer.apple.com/documentation/FoundationModels)
- [WWDC25: Meet the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/286/)
- [WWDC25: Deep dive into the Foundation Models framework](https://developer.apple.com/videos/play/wwdc2025/301/)
- [Foundation-Models-Framework-Example (GitHub)](https://github.com/rudrankriyam/Foundation-Models-Framework-Example)
- [FoundationChat Example App (GitHub)](https://github.com/Dimillian/FoundationChat)
