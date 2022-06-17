### Create-React-App with TypeScript
```
npx create-react-app . --template typescript
```

### Set remote origin
```
git remote add origin https://github.com/theyoojeonglee/moodtracker.git
```

### Allow code upload
```
cd .git
vi config
```
- change url to https://\<github-id\>:\<personal-access-token\>@github.com/theyoojeonglee/moodtracker.git

### Set user
```
git config user.name "github-id"
git config user.email "your-email-here"
