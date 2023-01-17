# Day 11 Task: Advance Git & GitHub for DevOps Engineers: Part-2
![image](https://user-images.githubusercontent.com/110786889/212747344-f3ea56cb-1b05-4567-a52b-0b103c014c90.png)

## Task-01

Create a new branch and make some changes to it.

![image](https://user-images.githubusercontent.com/110786889/212746418-a2e2d5dc-de32-4609-baf8-2ad19bf1c629.png)

Use git stash to save the changes without committing them.

![image](https://user-images.githubusercontent.com/110786889/212746771-029a7d1b-dd25-4cc4-a324-4f4760f95a2d.png)

Switch to a different branch, make some changes and commit them.

![image](https://user-images.githubusercontent.com/110786889/212746966-02af23d4-3bb0-4608-a2ed-6e441e96d07f.png)

Use git stash pop to bring the changes back and apply them on top of the new commits.

![image](https://user-images.githubusercontent.com/110786889/212747071-6688d360-f5c4-4982-a971-ad596c65da69.png)

![image](https://user-images.githubusercontent.com/110786889/212747546-526f8992-37fd-4faf-8f2a-e0baa64873dc.png)

Task-02
* In version01.txt of development branch add below lines after “This is the bug fix in development branch” that you added in Day10 and reverted to this commit.

* Line2>> After bug fixing, this is the new feature with minor alteration”

* Commit this with message “ Added feature2.1 in development branch”

* Line3>> This is the advancement of previous feature

* Commit this with message “ Added feature2.2 in development branch”

* Line4>> Feature 2 is completed and ready for release

* Commit this with message “ Feature2 completed”

All these commits messages should be reflected in Production branch too which will come out from Master branch (Hint: try rebase).
![image](https://user-images.githubusercontent.com/110786889/212932228-170ce72e-408c-4194-9508-768bcb3d8b82.png)
![image](https://user-images.githubusercontent.com/110786889/212932396-74fdbf56-6d5f-4060-b551-a287119b9808.png)

## Task-03
* In Production branch Cherry pick Commit “Added feature2.2 in development branch” and added below lines in it:
* Line to be added after Line3>> This is the advancement of previous feature
* Line4>>Added few more changes to make it more optimized.
* Commit: Optimized the feature

![image](https://user-images.githubusercontent.com/110786889/212935808-44336e1f-c745-44b8-9d4c-a6081426e5ec.png)

![image](https://user-images.githubusercontent.com/110786889/212936020-99d176cf-6d52-44de-9d44-c178c1789bda.png)

Thank you for reading, I hope you found this information helpful.
