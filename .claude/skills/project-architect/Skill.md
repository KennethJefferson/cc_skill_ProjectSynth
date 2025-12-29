# project-architect

Extract detailed architecture specifications from course transcripts for large project generation.

## Purpose

This skill analyzes course transcript files (.srt) and extracts a comprehensive architecture specification that enables chunked code generation. It's used for projects with many source transcripts (>15 files) where embedding all content in a single prompt would exceed context limits.

## When to Use

- Large projects with many source transcripts
- When you need to understand the complete architecture before generating code
- When project implementation spans many lectures with potential gaps

## Capabilities

1. **Read and analyze SRT transcript files** - Extract technical content from subtitle files
2. **Identify file structure** - Determine all files that need to be created
3. **Extract data models** - Database schemas, TypeScript interfaces, validation schemas
4. **Map API routes** - HTTP endpoints with methods, paths, request/response shapes
5. **Catalog components** - Pages, layouts, reusable UI components, hooks, contexts
6. **Identify patterns** - Design patterns, architectural decisions, best practices taught
7. **Determine build order** - Logical sequence for implementing files

## Output

Creates `architecture-{ProjectName}.json` in the course root with:

```json
{
  "project_name": "Project Name",
  "synthesized_name": "Project_ProjectName",
  "description": "Full project description",
  "tech_stack": ["Next.js", "TypeScript", "Prisma", "PostgreSQL"],
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0"
  },
  "dev_dependencies": {
    "typescript": "^5.0.0",
    "prisma": "^5.0.0"
  },
  "file_structure": [
    {
      "path": "src/models/User.ts",
      "purpose": "User data model with validation",
      "exports": ["User", "UserSchema", "CreateUserInput"]
    }
  ],
  "data_models": [
    {
      "name": "User",
      "orm_type": "prisma",
      "fields": [
        { "name": "id", "type": "String", "required": true },
        { "name": "email", "type": "String", "required": true },
        { "name": "name", "type": "String", "required": false }
      ],
      "relations": ["posts", "comments"]
    }
  ],
  "api_routes": [
    {
      "method": "POST",
      "path": "/api/auth/login",
      "description": "Authenticate user with email/password",
      "request_body": "{ email: string, password: string }",
      "response": "{ user: User, token: string }"
    }
  ],
  "components": [
    {
      "name": "LoginForm",
      "type": "component",
      "props": ["onSubmit", "isLoading"],
      "dependencies": ["Button", "Input", "useAuth"]
    }
  ],
  "key_patterns": [
    "Repository pattern for data access",
    "JWT authentication with refresh tokens",
    "Server Components with client interactivity islands"
  ],
  "build_order": [
    "prisma/schema.prisma",
    "src/lib/db.ts",
    "src/models/User.ts",
    "src/lib/auth.ts"
  ],
  "env_vars": [
    "DATABASE_URL",
    "JWT_SECRET",
    "NEXTAUTH_URL"
  ],
  "implementation_notes": [
    "Uses Next.js 14 App Router",
    "Server Actions for form mutations",
    "Prisma for database with PostgreSQL"
  ]
}
```

## Instructions

1. Use `Glob` to find all source SRT files listed in the prompt
2. Read each SRT file using `Read` tool
3. Extract all technical details:
   - File paths mentioned or implied
   - Code snippets and their locations
   - Database tables/models
   - API endpoints
   - React/Vue/etc components
   - npm packages used
4. Synthesize into a complete architecture spec
5. Write the JSON file to the specified path

## Important Notes

- Be thorough - the spec will guide chunked generation where each chunk only sees partial transcripts
- Include ALL files, even configuration files (package.json, tsconfig.json, etc.)
- Note dependencies between files to establish build order
- Capture implementation patterns that repeat across the codebase
- Include version numbers for dependencies when mentioned in transcripts
