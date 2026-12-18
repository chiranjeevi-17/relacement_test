QUICK STEPS FOR relacement_test (Jenkins + SonarQube)
=====================================================

1. Extract this folder anywhere (e.g., Desktop\relacement_test).

2. Create a new EMPTY repository on GitHub:
   - Owner: chiranjeevi-17
   - Name: relacement_test
   - Keep it Public (or use a Personal Access Token if Private).

3. Push this folder to GitHub (open PowerShell inside relacement_test):
   git init
   git add .
   git commit -m "Initial commit for relacement_test"
   git branch -M main
   git remote add origin https://github.com/chiranjeevi-17/relacement_test.git
   git push -u origin main

4. In SonarQube (http://localhost:9000):
   - Create a project manually with Project Key: relacement_test
   - Generate a token and copy it.

5. In Jenkins (http://localhost:8080):
   - Manage Jenkins -> System -> SonarQube servers:
     Name: SonarQube
     Server URL: http://localhost:9000
     Server authentication token: (paste your SonarQube token as Secret text credential)
   - Create a New Item -> Pipeline -> Name: relacement_test
   - Under Pipeline:
     Definition: Pipeline script from SCM
     SCM: Git
     Repository URL: https://github.com/chiranjeevi-17/relacement_test.git
     Branch Specifier: */main
     Script Path: Jenkinsfile
   - Save -> Click "Build Now"
