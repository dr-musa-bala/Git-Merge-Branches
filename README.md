# Nautilus Git Branching and Merging Task

## 📌 Task Overview
The Nautilus application development team is working on a project repository located at `/opt/media.git`.  
This repository has already been cloned on the **Storage Server** at:



The DevOps team was assigned the task of creating a new feature branch, adding a file, merging it back into the master branch, and pushing the changes to the remote repository.

---

## 🎯 Objectives
- Create a new branch named **xfusion** from the **master** branch  
- Copy the file `/tmp/index.html` into the repository  
- Add and commit the file on the **xfusion** branch  
- Merge the **xfusion** branch into **master**  
- Push changes to the remote repository for **both branches**

---

## 🛠️ Prerequisites
- Access to the **Storage Server** in Stratos DC
- Git installed on the server
- Repository already cloned at `/usr/src/kodekloudrepos/media`

---

## 🚀 Step-by-Step Solution

### 1️⃣ Navigate to the Repository
```bash
cd /usr/src/kodekloudrepos/media
2️⃣ Create and Switch to the New Branch
git checkout -b xfusion

3️⃣ Copy the Required File
cp /tmp/index.html .

4️⃣ Add and Commit the File
git add index.html
git commit -m "Add index.html file from /tmp"

5️⃣ Push the New Branch to Origin
git push -u origin xfusion

6️⃣ Switch Back to Master Branch
git checkout master

7️⃣ Merge xfusion into Master
git merge xfusion

8️⃣ Push Master Branch to Origin
git push origin master

✅ Final Result

The index.html file has been added successfully

The xfusion branch was created and pushed to the remote repository

Changes were merged into the master branch

Both branches are now up to date on the origin repository

📚 Key Git Commands Used

git checkout -b – Create and switch to a new branch

git add – Stage changes

git commit – Commit changes

git merge – Merge branches

git push – Push changes to remote repository

🏁 Status

✔ Task completed successfully
