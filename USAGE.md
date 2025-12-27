# Usage Guide

Complete guide for using ProjectSynthesizer skills to extract and generate working projects from course transcripts.

## Table of Contents

- [Quick Start](#quick-start)
- [Skill Trigger Phrases](#skill-trigger-phrases)
- [Best Practices](#best-practices)
- [Tips & Tricks](#tips--tricks)
- [Complete Example Scenario](#complete-example-scenario)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

1. Navigate to a course folder containing `.srt` transcript files
2. Run discovery: `"Discover projects in this course"`
3. Review the manifest: `project-findings.json`
4. Generate projects: `"Generate all projects"`

---

## Skill Trigger Phrases

### project-discovery

Use these prompts to trigger the discovery skill:

| Prompt | Use Case |
|--------|----------|
| `"Discover projects in this course"` | Standard discovery |
| `"Analyze this course for projects"` | Alternative trigger |
| `"What projects are taught in these transcripts?"` | Query-style |
| `"Find all hands-on projects in this folder"` | Explicit search |
| `"Scan the SRT files for teachable projects"` | Technical phrasing |
| `"Create a project manifest from these transcripts"` | Manifest-focused |

**Output**: Creates `project-findings.json` manifest file.

### project-generator

Use these prompts to trigger the generator skill:

| Prompt | Use Case |
|--------|----------|
| `"Generate all projects"` | Generate everything from manifest |
| `"Generate proj_001"` | By project ID |
| `"Generate Project_ReactTodoApp"` | By synthesized name |
| `"Build the TodoApp project"` | By simple name |
| `"Create the authentication project from the manifest"` | Descriptive |
| `"Generate projects 1 and 3"` | Selective generation |

**Output**: Creates complete project in `CODE/__CC_Projects/[ProjectName]/`

---

## Best Practices

### Before Discovery

1. **Verify SRT files exist**
   ```
   "List all .srt files in this directory"
   ```

2. **Check for previous runs**
   ```
   "Is there an existing project-findings.json or progress.json?"
   ```

3. **Understand course structure**
   ```
   "Show me the folder structure of this course"
   ```

### During Discovery

1. **Let discovery complete fully** - Don't interrupt mid-analysis
2. **Review the manifest** before generating - Check project names and descriptions
3. **Verify tech stack detection** - Ensure detected technologies are correct

### During Generation

1. **Generate one project first** as a test before batch generation
2. **Check generated code compiles/runs** before moving to next project
3. **Review CLAUDE.md** in generated projects for context

### After Generation

1. **Test the generated projects**
   ```bash
   cd CODE/__CC_Projects/Project_Name
   npm install  # or pip install -r requirements.txt
   npm run dev  # or python run.py
   ```

2. **Verify all features work** as described in the course

---

## Tips & Tricks

### Tip 1: Preview Before Generating

After discovery, ask Claude to summarize:
```
"Summarize what you found in the manifest -
what projects will be generated and what tech do they use?"
```

### Tip 2: Selective Generation

Generate only specific projects:
```
"Generate only the beginner-level projects"
"Generate proj_002 and proj_003, skip proj_001"
"Generate just the React projects, not the Node ones"
```

### Tip 3: Re-run Discovery

If you want fresh analysis:
```
"Re-run discovery from scratch, ignore previous progress"
```

### Tip 4: Check Generation Status

Query manifest status:
```
"Show me which projects have been generated and which are pending"
```

### Tip 5: Custom Project Names

Override generated names:
```
"Generate proj_001 but name it Project_MyCustomName instead"
```

### Tip 6: Debug Mode

For verbose output, set environment variable:
```bash
DEBUG=1 claude
```

### Tip 7: Handling Large Courses

For courses with many projects:
```
"Discover projects, then generate them one at a time,
waiting for my approval between each"
```

---

## Complete Example Scenario

Let's walk through a complete end-to-end example. Assume we have a React course in this folder:

### Course Structure

```
ReactMasterclass/
├── 01_Introduction.srt
├── 02_ReactBasics.srt
├── 03_TodoApp_Part1.srt
├── 04_TodoApp_Part2.srt
├── 05_TodoApp_Part3.srt
├── 06_StateManagement.srt
├── 07_AuthSystem_Part1.srt
├── 08_AuthSystem_Part2.srt
├── 09_Deployment.srt
└── 10_Conclusion.srt
```

### Step 1: Navigate to Course

```bash
cd /path/to/ReactMasterclass
claude
```

### Step 2: Run Discovery

**You say:**
```
Discover what projects are taught in this course
```

**Claude responds:**
```
## Discovery Complete

**Course**: /path/to/ReactMasterclass
**Projects Found**: 2

### Project 1: TodoApp
- **Generated Name**: Project_ReactTodoWithLocalStorage
- **Description**: A React todo application with CRUD operations
  and local storage persistence
- **Source Files**: 03_TodoApp_Part1.srt, 04_TodoApp_Part2.srt,
  05_TodoApp_Part3.srt
- **Tech Stack**: React, JavaScript, CSS, LocalStorage
- **Complexity**: Beginner

### Project 2: AuthSystem
- **Generated Name**: Project_ReactAuthWithJWT
- **Description**: JWT-based authentication system with login,
  register, and protected routes
- **Source Files**: 07_AuthSystem_Part1.srt, 08_AuthSystem_Part2.srt
- **Tech Stack**: React, Node.js, Express, JWT, MongoDB
- **Complexity**: Intermediate

**Skipped Files**:
01_Introduction.srt, 02_ReactBasics.srt, 06_StateManagement.srt,
09_Deployment.srt, 10_Conclusion.srt

---
Manifest saved to: project-findings.json
```

### Step 3: Review Manifest (Optional)

**You say:**
```
Show me the project-findings.json
```

**Claude shows the manifest content for your review.**

### Step 4: Generate First Project

**You say:**
```
Generate the TodoApp project
```

**Claude responds:**
```
## Generation Complete

**Project**: Project_ReactTodoWithLocalStorage
**Location**: CODE/__CC_Projects/Project_ReactTodoWithLocalStorage/
**Status**: Success

### Files Created (14)
- CLAUDE.md
- README.md
- USAGE.md
- CHANGELOG.md
- package.json
- vite.config.js
- index.html
- src/main.jsx
- src/App.jsx
- src/App.css
- src/components/TodoList.jsx
- src/components/TodoItem.jsx
- src/components/AddTodo.jsx
- src/hooks/useLocalStorage.js

### To Run
cd CODE/__CC_Projects/Project_ReactTodoWithLocalStorage
npm install
npm run dev
```

### Step 5: Test the Project

```bash
cd CODE/__CC_Projects/Project_ReactTodoWithLocalStorage
npm install
npm run dev
```

Open browser to `http://localhost:5173` and verify the todo app works.

### Step 6: Generate Remaining Projects

**You say:**
```
Generate the remaining projects
```

**Claude generates Project_ReactAuthWithJWT...**

### Step 7: Verify Completion

**You say:**
```
Show me the status of all projects
```

**Claude responds:**
```
## Project Status

| ID | Name | Status | Location |
|----|------|--------|----------|
| proj_001 | Project_ReactTodoWithLocalStorage | complete | CODE/__CC_Projects/Project_ReactTodoWithLocalStorage |
| proj_002 | Project_ReactAuthWithJWT | complete | CODE/__CC_Projects/Project_ReactAuthWithJWT |

All projects generated successfully.
Course status: complete
```

### Final Output Structure

```
ReactMasterclass/
├── progress.json                    # status: "complete"
├── project-findings.json            # manifest with both projects
├── [original .srt files]
└── CODE/
    └── __CC_Projects/
        ├── Project_ReactTodoWithLocalStorage/
        │   ├── CLAUDE.md
        │   ├── README.md
        │   ├── USAGE.md
        │   ├── CHANGELOG.md
        │   ├── package.json
        │   ├── vite.config.js
        │   ├── index.html
        │   └── src/
        │       ├── main.jsx
        │       ├── App.jsx
        │       ├── App.css
        │       ├── components/
        │       │   ├── TodoList.jsx
        │       │   ├── TodoItem.jsx
        │       │   └── AddTodo.jsx
        │       └── hooks/
        │           └── useLocalStorage.js
        └── Project_ReactAuthWithJWT/
            ├── CLAUDE.md
            ├── README.md
            ├── USAGE.md
            ├── CHANGELOG.md
            ├── package.json
            └── src/
                ├── [frontend files]
                └── [backend files]
```

---

## Troubleshooting

### "No projects found"

**Cause**: Transcripts may be purely theoretical or tool-focused.

**Solution**:
```
"Explain why no projects were found in the transcripts"
```

### Discovery stuck or interrupted

**Cause**: Previous run left `progress.json` with status "started".

**Solution**:
```
"Delete progress.json and restart discovery"
```

### Generated code doesn't compile

**Cause**: Missing dependencies or incorrect versions.

**Solution**:
1. Check `package.json` for missing deps
2. Ask Claude: `"Fix the compilation errors in Project_X"`

### Wrong tech stack detected

**Cause**: Ambiguous transcript content.

**Solution**:
```
"Re-generate proj_001 using React and TypeScript, not JavaScript"
```

### Want to regenerate a project

**Cause**: Need fresh generation.

**Solution**:
```
"Delete and regenerate Project_ReactTodoApp from scratch"
```
