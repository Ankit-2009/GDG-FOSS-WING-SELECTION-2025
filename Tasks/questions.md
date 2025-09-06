### Answer the following questions in you own words.

> It's not necessary that you have to know and answer all the questions. Just answer the ones
> you know and write in your own words.

1. Give the difference between the remotes - upstream and origin - with an example.

You answer:

Upstream is like the original remote repositories while the origin is the one we made our fork from
Ex-

`git fetch upstream`: update changes from original repository if any
`git push --set-upstream origin <branch_name>`: Pushes `<banch_name>` to our forked reoi

2. You have two branches A and B and you have currently made some changes in branch A.
You want to move into branch B but do not want to commit the current changes in branch A.
What will you do?

You answer:

3. You were assigned a work to implement a feature and create a PR to your organization's remote repository.
For this you made a branch (say A) and made some changes and committed them. Now you moved to some other branch 
(say B) to do some other assigned work. But later you realized that have to complete the task assigned earlier 
first and committed some changes in branch B which are meant for branch A. How will you use git to bring the 
changes from branch B to branch A?

We will use git stash followed by    git stash pop to temporarily save the uncommitted changes

You answer:

3. What is the difference between fetching changes and pulling changes?

Your answer: 

Fetch is used for reviewing other feature branch before merging into master branch, while pull immediately merge it, fetch is preferred to avoid merge conflict

4. What does -i flag stand for? What is it's significance in git?

You answer:

5. You are working in an organization that follows very strict guidelines for PRs and commits.
You made three commits in your PR and the maintainer says you were supposed to make a single commit.
What will you do in this case?

You answer:

6. Explain `git merge` and `git rebase` with example(s).

You answer:
Using `git merge` we combine two branch, while the `git rebase`can be used to move one branch over other which results in history to be like clean linear structure

7. Write the flow how you create a repository and push changes to it. Also mention the commands used at each step.

You answer:
Here are the following steps:

>1. Initialize git using `git init`
>2. Add remote using `git remote add origin <url>` or you can manually create a repository from GitHub
>3. Add all files you need to add using `git add <filename>` or you can use `git add .` to recursivley add all files excluding the one ignored one from `.gitignore`
>4. Commit the changes using `git commit m -"<message>"`
>5. Push the changes made using `git push origin main`

8. How would you prevent a file or folder from getting tracked by git?

Your answer:
we can use `.gitignore` and mention all files or folder we want to exclude, like for node modules

9. You did not implement the step you mentioned in question 8 and now you have committed and pushed your database's
secret key to the github. How will you remove the key from your git's commit history to avoid any misuse?

You answer:

---