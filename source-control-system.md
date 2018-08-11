1. **TFS**

2. **SVN**

3. **GitHub**
 
*  A web-based hosting service for version control using Git. 
*  Mostly used for computer code; offers the distributed version control and source code management (SCM) functionality of Git. 
*  Access control and bug tracking, feature requests, task management, and wikis etc. features for every project are provided.

4. **Guide of GitHub**
* **Create a branch in your project** 
- you're creating an environment where you can try out new ideas. Changes you make on a branch don't affect the master branch, so you're free to experiment and commit changes, your branch won't be merged until it's ready to be reviewed by someone you're collaborating with.
> Branching is a core concept in Git, and the entire GitHub Flow is based upon it. There's only one rule: anything in the master branch is always deployable.

* **Add a commit** 
-Once your branch has been created, it's time to start making changes. Whenever you add, edit, or delete a file, you're making a commit, and adding them to your branch. This process of adding commits keeps track of your progress as you work on a feature branch.
> Commit messages are important, since Git tracks your changes and then displays them as commits once they're pushed to the server. Clear commit messages make it easier for people to follow along and provide feedback.

* **Open a Pull Request** 
-Pull Requests are useful for contributing to open source projects and for managing changes to shared repositories. If you're using a Fork & Pull Model, Pull Requests provide a way to notify project maintainers about the changes you'd like them to consider. If you're using a Shared Repository Model, Pull Requests help start code review and conversation about proposed changes before they're merged into the master branch.

* **Push to your branch**

* **Deploy**

Deploy code from a branch for final testing in production before merging to master.

Once your pull request has been reviewed and the branch passes your tests, you can deploy your changes to verify them in production. If your branch causes issues, you can roll it back by deploying the existing master into production.

* **Merge**
Merge your code into the master branch.


