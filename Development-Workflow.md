## Development Workflow

1. Find task to do
2. Create an issue for the task (Title, Short Description, Assign it to yourself)
3. Make sure you are on master on your machine. (**git checkout master**)
4. Make sure master is up to date. (**git fetch origin** -> **git merge origin/master**)
5. Create a branch for your issue. (**git checkout -b (name of issue)**)
6. Do work...
7. When done... 

** OR if checkpoint, just don't merge**
* Highly recommend creating a pull-request before you leave to do other things, so that you have something to refer back to incase you forget your branch name
8. **git add -A**
9. **git commit -m "(insert message here)"**
10. **git push (name of your remote) (name of branch)**
11. Go into GitHub -> Pull-Request -> Create a Pull-Request **OR** Do it from the branch menu **OR** in the code section at the top


### IMPORTANT: Try to make sure that 2 people are not working on the same thing at the same time
