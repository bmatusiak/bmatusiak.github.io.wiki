It is really frustrating when you suddenly see your last commit code consist of multiple .DS_Store files everywhere and you do not even remember adding them into your repository. 

So, in this article, I am going to explain how to remove .DS_Store files from your git repositories. 
## What is this [.DS_Store](https://en.wikipedia.org/wiki/.DS_Store) file?
.DS_Store stands for Desktop Services Store and it holds meta-information about your folder’s thumbnails, settings, etc. in macOS operating system. These files are created any time you navigate to a file or folder from the Finder on a Mac. 
## How to remove .DS_Store files?
If you have already committed .DS_Store files to your repository, then use the below command:

```
git rm --cached .DS_Store

git add .

git commit -m "Remove .DS_Store from current directory"

git push origin master 
```
This command will remove .DS_Store file from the current directory and then you just need to add .DS_Store to your root .gitignore file.
But if you have .DS_Store files all over your project, then copy and paste this to find and remove all of the files from the repository: 

```
 find . -name .DS_Store -print0 | xargs -0 git rm --ignore-unmatch

git add .

git commit -m "Remove .DS_Store from everywhere"

git push origin master 
```
## Global configuration to exclude .DS_Store files in all repositories in future

To prevent this from happening in the future we can set global gitignore file in the home directory
```
echo .DS_Store >> ~/.gitignore_global

git config --global core.excludesfile ~/.gitignore_global 
```
And that’s it, now .DS_Store is completely removed and ignored from your current and future repositories.

https://www.linkedin.com/pulse/how-remove-dsstore-files-from-git-repositories-chandan-thakur/