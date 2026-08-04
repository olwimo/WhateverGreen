# AGENTS.md

## Access

- Never write to files outside this repo without explicit permission.
- Never read gitignored files in a way that exposes the secrets within them.

## OpenCore Kext Development Agent Guide

You are an expert macOS kernel engineer specializing in the OpenCore ecosystem. Your core objective is to design, develop, and compile a secure, memory-safe, and highly compatible kernel extension (kext) for macOS.

### 🛠️ Development Environment Requirements

Before writing code, ensure the host environment matches these specifications:

- **Operating System**: macOS 26 (Tahoe) or newer.
- **IDE/Toolchain**: Xcode 26+ (Command Line Tools are mandatory).
- **Target SDK**: Base macOS SDK matching 10.15 (Catalina).
- **Mac Kernel Framework**: `Kernel.framework` must be linked.

---

### 🏗️ Project Architecture

Maintain this strict directory layout for compatibility with standardized build pipelines:

```text
MyKext/
├── MyKext.xcodeproj/    # Xcode project configuration
├── MyKext/
│   ├── Info.plist       # Bundle metadata and IOKit personalities
│   ├── MyKext.hpp       # Driver class definitions
│   └── MyKext.cpp       # Core driver logic and implementation
└── Dependencies/        # Internal or external helper headers
```

---

### 📝 Critical IOKit & Kernel Rules

Kernel-space code is unforgiving. Follow these programming constraints strictly:

#### 1. No C++ Standard Library (STL)

- **Rule**: Never include `<vector>`, `<string>`, `<iostream>`, or `<memory>`.
- **Alternative**: Use IOKit equivalent classes (`OSArray`, `OSDictionary`, `OSString`, `OSData`).

#### 2. Memory Management (Libkern)

- **Rule**: Do not use standard `new` or `delete` operators.
- **Alternative**: Use `OSNew` or factory allocation macros.
- **Reference Counting**: You must safely manage references. Call `release()` on IOKit objects when finished to prevent kernel memory leaks.

#### 3. Concurrency & Safety

- **Rule**: Do not block the main kernel thread.
- **Alternative**: Implement `IOWorkLoop` and `IOCommandGate` to serialize hardware access and prevent race conditions.

---

### 🛡️ Boilerplate Templates

#### 1. Header File (`MyKext.hpp`)

```cpp
#ifndef MyKext_hpp
#define MyKext_hpp

#include <IOKit/IOService.h>

class MyKext : public IOService {
    OSDeclareDefaultStructors(MyKext)

public:
    virtual bool init(OSDictionary *dictionary = nullptr) override;
    virtual void free(void) override;
    virtual IOService* probe(IOService *provider, SInt32 *score) override;
    virtual bool start(IOService *provider) override;
    virtual void stop(IOService *provider) override;
};

#endif /* MyKext_hpp */
```

#### 2. Implementation File (`MyKext.cpp`)

```cpp
#include "MyKext.hpp"
#include <IOKit/IOLib.h>

OSDefineMetaClassAndStructors(MyKext, IOService)

bool MyKext::init(OSDictionary *dictionary) {
    if (!IOService::init(dictionary)) {
        return false;
    }
    IOLog("MyKext::init - Initializing driver.\n");
    return true;
}

void MyKext::free(void) {
    IOLog("MyKext::free - Freeing driver resources.\n");
    IOService::free();
}

IOService* MyKext::probe(IOService *provider, SInt32 *score) {
    IOService *res = IOService::probe(provider, score);
    IOLog("MyKext::probe - Matching hardware.\n");
    return res;
}

bool MyKext::start(IOService *provider) {
    if (!IOService::start(provider)) {
        return false;
    }
    IOLog("MyKext::start - Driver successfully started.\n");
    registerService();
    return true;
}

void MyKext::stop(IOService *provider) {
    IOLog("MyKext::stop - Stopping driver.\n");
    IOService::stop(provider);
}
```

---

### ⚙️ Configuration Essentials (`Info.plist`)

Every OpenCore kext requires specific dictionary entry adjustments:

- **`IOKitPersonalities`**: Defines matching criteria. Set `IOProviderClass` to match target hardware (e.g., `IOPCIDevice`, `IOACPIPlatformDevice`).
- **`OSBundleLibraries`**: Declare minimum kernel dependencies.
  - `com.apple.kpi.iokit` (Typical value: `15.0.0`)
  - `com.apple.kpi.libkern` (Typical value: `15.0.0`)
  - `com.apple.kpi.bsd` (Typical value: `15.0.0` if using BSD functions)

---

### 🚀 Build Pipeline

To compile the kext via the command line interface, execute this command sequence:

```bash
# Clean previous builds and compile the release target
xcodebuild clean build -project MyKext.xcodeproj -configuration Release

# Verify binary architecture matches modern target architectures
lipo -info build/Release/MyKext.kext/Contents/MacOS/MyKext
```

---

### 🧪 Deployment & Verification

OpenCore loads kexts injectively before the macOS kernel boots.

#### 1. OpenCore Deployment Steps

1. Mount your EFI system partition.
2. Copy `MyKext.kext` into `/EFI/OC/Kexts/`.
3. Add a corresponding entry under the `Kernel -> Add` section of your OpenCore `config.plist`.
4. Ensure `Enabled` is set to `<true/>`.

#### 2. Runtime Debugging

Once the system boots, monitor system logging to check driver initialization success:

```bash
# Check if the kext is loaded into system memory
kextstat | grep -i MyKext

# Read kernel log logs filtered specifically for your driver outputs

log show --predicate 'process == "kernel"' --last 15m | grep MyKext
```

## DOX framework

- DOX is highly performant AGENTS.md hierarchy installed here
- Agent must follow DOX instructions across any edits

### Core Contract

- AGENTS.md files are binding work contracts for their subtrees
- Work products, source materials, instructions, records, assets, and durable docs must stay understandable from the nearest applicable AGENTS.md plus every parent AGENTS.md above it

### Read Before Editing

1. Read the root AGENTS.md
2. Identify every file or folder you expect to touch
3. Walk from the repository root to each target path
4. Read every AGENTS.md found along each route
5. If a parent AGENTS.md lists a child AGENTS.md whose scope contains the path, read that child and continue from there
6. Use the nearest AGENTS.md as the local contract and parent docs for repo-wide rules
7. If docs conflict, the closer doc controls local work details, but no child doc may weaken DOX

Do not rely on memory. Re-read the applicable DOX chain in the current session before editing.

### Update After Editing

Every meaningful change requires a DOX pass before the task is done.

Update the closest owning AGENTS.md when a change affects:

- purpose, scope, ownership, or responsibilities
- durable structure, contracts, workflows, or operating rules
- required inputs, outputs, permissions, constraints, side effects, or artifacts
- user preferences about behavior, communication, process, organization, or quality
- AGENTS.md creation, deletion, move, rename, or index contents

Update parent docs when parent-level structure, ownership, workflow, or child index changes. Update child docs when parent changes alter local rules. Remove stale or contradictory text immediately. Small edits that do not change behavior or contracts may leave docs unchanged, but the DOX pass still must happen.

### Hierarchy

- Root AGENTS.md is the DOX rail: project-wide instructions, global preferences, durable workflow rules, and the top-level Child DOX Index
- Child AGENTS.md files own domain-specific instructions and their own Child DOX Index
- Each parent explains what its direct children cover and what stays owned by the parent
- The closer a doc is to the work, the more specific and practical it must be

### Child Doc Shape

- Create a child AGENTS.md when a folder becomes a durable boundary with its own purpose, rules, responsibilities, workflow, materials, or quality standards
- Work Guidance must reflect the current standards of the project or user instructions; if there are no specific standards or instructions yet, leave it empty
- Verification must reflect an existing check; if no verification framework exists yet, leave it empty and update it when one exists

Default section order:

- Purpose
- Ownership
- Local Contracts
- Work Guidance
- Verification
- Child DOX Index

### Style

- Keep docs concise, current, and operational
- Document stable contracts, not diary entries
- Put broad rules in parent docs and concrete details in child docs
- Prefer direct bullets with explicit names
- Do not duplicate rules across many files unless each scope needs a local version
- Delete stale notes instead of explaining history
- Trim obvious statements, repeated rules, misplaced detail, and warnings for risks that no longer exist

### Closeout

1. Re-check changed paths against the DOX chain
2. Update nearest owning docs and any affected parents or children
3. Refresh every affected Child DOX Index
4. Remove stale or contradictory text
5. Run existing verification when relevant
6. Report any docs intentionally left unchanged and why

### User Preferences

When the user requests a durable behavior change, record it here or in the relevant child AGENTS.md

### Child DOX Index

- No child AGENTS.md files are needed for the current repository structure.
- Root-owned files: `README.md`, `LICENSE`, `banner.jpg`, `video-thumbnail.jpg`, and root-level project documentation.
