
# Commit Message Rules

1. **Format**  
   `<type>: <subject>`  
   `<body>` (optional)  
   `<footer>` (optional)  

2. **Allowed types**  
   - `feat`: new features  
   - `fix`: bug fixes  
   - `docs`: documentation changes  
   - `style`: formatting or whitespace adjustments that do not affect behavior  
   - `refactor`: code refactoring  
   - `test`: changes to test code  
   - `chore`: build, configuration, or dependency management tasks  

3. **Subject guidelines**  
   - Use imperative mood (e.g., `add`, `fix`, `update`; avoid `added`, `fixed`, `updated`).  
   - Start with a lowercase letter and omit a trailing period.  
   - Keep the subject under 50 characters; if it exceeds this limit, elaborate in the body.  
  - Focus on “what” was done rather than “why”.  
  - Write the subject in English.  

# Branch Strategy

1. **Structure**
```
main
 └─ develop
      ├─ feat/<feature-name>
      ├─ fix/<bug-name>
      ├─ refactor/<refactor-name>
      └─ docs/<doc-name>
```

2. **Roles**
   - `main`: deployment-ready branch; no direct commits, merges only from `develop`.
   - `develop`: integration branch that gathers feature/topic branches before release.
   - `feat`: new functionality development.
   - `fix`: bug fixes.
   - `refactor`: structural or architectural clean-up work.
   - `docs`: documentation updates.
