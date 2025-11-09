# Windows Auto-Clicker Design Document

**Date:** 2025-11-09
**Project:** Auto-Click (Windows Desktop Application)
**Type:** Sequential Auto-Clicker with WPF

## 1. Project Overview

### Purpose
A Windows-only desktop auto-clicker application that allows users to configure multiple click positions that execute in sequential order. Similar to mobile auto-clicker apps but designed for desktop use cases.

### Key Requirements
- Windows-only application
- Simple clicking functionality (single clicks, no complex patterns)
- Standard window UI (not overlay)
- Sequential clicking behavior (Step 1 → Step 2 → Step 3...)
- Multiple clicker support
- Visual position configuration

## 2. Architecture

### Technology Stack
- **Framework:** WPF (.NET)
- **Language:** C#
- **UI Pattern:** MVVM (Model-View-ViewModel)
- **Input Simulation:** Windows SendInput API
- **Data Storage:** JSON files
- **Testing:** NUnit/MSTest

### Core Components

#### Models
```csharp
public enum ClickMode
{
    Simultaneous,  // Future feature
    Sequential      // Primary implementation
}

public class AutoClickerProject
{
    public string ProjectName { get; set; }
    public ClickMode Mode { get; set; }
    public List<ClickerStep> Steps { get; set; }
    public bool IsLooping { get; set; }
    public int LoopCount { get; set; }
}

public class ClickerStep
{
    public int Id { get; set; }
    public string Description { get; set; }
    public Point Position { get; set; }
    public ClickType ClickType { get; set; }
    public int DelayAfterMs { get; set; }
    public bool IsEnabled { get; set; }
    public Color VisualColor { get; set; }
}
```

#### Services
- **ExecutionController:** Orchestrates sequential clicking
- **PositionCaptureService:** Captures screen coordinates
- **SecurityValidator:** Validates click permissions
- **FileService:** Handles project save/load operations

#### Views
- **MainWindow:** Primary interface with step management
- **StepDetailView:** Individual step configuration dialog
- **PositionCaptureOverlay:** Transparent overlay for position selection

## 3. User Interface Design

### Main Window Layout
- **Left Panel:** Project settings and mode selection
- **Center:** Screen preview with clickable position selector
- **Right Panel:** Steps list with drag-drop reordering
- **Bottom:** Control buttons (Start, Stop, Add Step, Remove)

### Key UI Elements
- **Steps List:** Numbered list showing execution order
- **Add Position Button:** Enters position capture mode
- **Start/Stop Controls:** Global execution control
- **Loop Settings:** Configure looping behavior
- **Visual Indicators:** On-screen numbered overlays

### User Interaction Flow
1. User clicks "Add Step"
2. Application enters "Position Capture Mode"
3. User clicks target position on screen
4. Step is created with next available number
5. User configures step details (delay, click type)
6. User can reorder steps with drag-drop
7. User starts execution to run sequence

## 4. Sequential Clicking System

### Execution Algorithm
```csharp
public async Task StartSequential()
{
    var enabledSteps = Steps.Where(s => s.IsEnabled).ToList();

    do {
        foreach (var step in enabledSteps)
        {
            HighlightStep(step.Id);
            await PerformClick(step.Position, step.ClickType);
            await Task.Delay(step.DelayAfterMs);

            if (!IsRunning) break;
        }
    } while (IsLooping && IsRunning && LoopCount != 0);
}
```

### Visual Feedback
- Numbered overlays show sequence order (1, 2, 3...)
- Current step highlighted during execution
- Progress bar showing sequence completion
- Crosshair cursor during position capture

## 5. Error Handling & Safety

### Security Measures
- **Position Validation:** Prevents clicking on system areas
- **UAC Protection:** Blocks clicks on admin privilege prompts
- **Window Focus Detection:** Pauses execution if target window loses focus
- **Emergency Stop:** Immediate stop on mouse movement or key press

### Error Recovery
- **Auto-save:** Saves project every 30 seconds during editing
- **Backup System:** Maintains 5 previous versions
- **Recovery Mode:** Restores unsaved work after crashes

## 6. File Management

### Project Structure
```
AutoClicker/
├── Projects/
│   ├── MyProject.autoclick
│   ├── GameAutomation.autoclick
│   └── FormFiller.autoclick
├── Settings/
│   ├── app-settings.json
│   └── hotkeys.json
└── Logs/
    └── execution-logs.txt
```

### File Format (.autoclick)
```json
{
    "projectName": "My Automation",
    "mode": "Sequential",
    "isLooping": true,
    "loopCount": 0,
    "steps": [
        {
            "id": 1,
            "description": "Click Login Button",
            "position": { "x": 500, "y": 300 },
            "clickType": "Left",
            "delayAfterMs": 1000,
            "isEnabled": true
        }
    ]
}
```

## 7. Hotkey Support

### Default Hotkeys
- **F6:** Start/Stop execution
- **F7:** Add new position
- **F8:** Quick toggle enable/disable
- **ESC:** Emergency stop

All hotkeys are globally configurable.

## 8. Testing Strategy

### Unit Testing
- Sequential execution order verification
- Position coordinate capture accuracy
- File save/load operations
- Configuration validation

### Integration Testing
- Virtual desktop testing for safe click simulation
- Performance testing for high-frequency clicking
- Memory leak testing for long-running sessions
- Multi-monitor support testing

### User Acceptance Testing
- Common automation scenarios (form filling, gaming, data entry)
- Accessibility testing for keyboard-only operation
- Windows version compatibility (10, 11)

## 9. Deployment

### Build Configuration
- **Debug:** Full logging, test features enabled
- **Release:** Optimized, minimal logging
- **Portable:** Single EXE with no installation required

### Distribution Options
1. **Microsoft Store** (for easy updates and trust)
2. **Direct download** from website/GitHub
3. **Chocolatey package** for enterprise deployment

## 10. Future Enhancements

### Potential Features (Post-MVP)
- **Simultaneous Mode:** Multiple clickers firing independently
- **Advanced Click Patterns:** Double-clicks, drag operations
- **Script Support:** Programmable sequences with conditional logic
- **Image Recognition:** Smart clicking based on visual patterns

### Platform Expansion
- **Cross-platform support** using WinUI 3
- **Web-based configuration** interface
- **Mobile companion app** for remote control

---

## Decision Summary

This design document captures the agreed-upon architecture and requirements for the Windows Auto-Clicker application. The sequential clicking system with numbered steps provides a clear, user-friendly approach to desktop automation while maintaining safety and reliability.

Key architectural decisions:
- WPF for reliable Windows integration
- MVVM for maintainable code structure
- JSON for human-readable project files
- SendInput API for accurate click simulation
- Sequential execution as primary feature

The design is ready for implementation planning and development.