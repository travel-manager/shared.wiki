The best way to explain the way our Git works is by watching the following video:
> [Video on automated Git repositories](https://youtu.be/qRdht9CS_No?t=210)

### Checklist for handeling an issue
* checkout to develop
* checkout to a fix branch with the following name `fix/<issue-number>`
* fix issue
* intermittently commit executable code, with appropriate name
* git add .
* git commit -m "Fixes #"Fixes #<Issue-number>"
* [] push changes
* git push -u origin fix/<issue-number>
* [] Create pull request
* [] Add to project
* [] check automated kanban
* [] merge pull request
* [] check automated kanban 
