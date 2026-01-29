---

# README: Creating a New Feature Branch in Nautilus Repository

## **Project Overview**

The Nautilus development team maintains several repositories under `/usr/src/kodekloudrepos/`. One of these repositories, **`cluster`**, contains the official codebase for the Cluster application.

Recently, the developers decided to implement new features in the application. To maintain code stability and support collaborative development, they wanted to create a separate branch for these features.

**Objective:**
Create a new branch `xfusioncorp_cluster` from the `master` branch without making any changes to the existing code.

---

## **Environment**

* **Server:** Storage Server in Stratos DC (`ststor01`)
* **Repository Path:** `/usr/src/kodekloudrepos/cluster`
* **Base Branch:** `master`
* **New Branch:** `xfusioncorp_cluster`
* **Tools Required:** Git (installed via `yum` or pre-installed)
* **Permissions:** Root access may be required to access `/usr/src/kodekloudrepos` directories.

---

## **Step-by-Step Procedure**

### 1. SSH into the Storage Server

Connect to the server where the repository resides:

```bash
ssh natasha@ststor01
```

> **Note:** Replace `natasha` with your username if different.

---

### 2. Switch to Root User (if required)

Some directories are owned by `root`. Switch to root to avoid permission issues:

```bash
sudo -i
```

---

### 3. Navigate to the Repository

Change directory to the Cluster repository:

```bash
cd /usr/src/kodekloudrepos/cluster
```

---

### 4. Ensure You Are on the Master Branch

Checkout the latest `master` branch to use as a base:

```bash
git checkout master
git pull origin master
```

> **Explanation:** This ensures the new branch is based on the most recent and stable code.

---

### 5. Create the New Branch

Create a new branch named `xfusioncorp_cluster` from `master`:

```bash
git checkout -b xfusioncorp_cluster
```

> **Explanation:** The `-b` flag creates a new branch and switches to it immediately.
---

### 6. Verify the New Branch

List all local branches to confirm creation:

```bash
git branch
```

Expected output:


```
  master
* xfusioncorp_cluster
```

---

### 7. Push the New Branch to Remote Repository

To make the branch available for collaboration:

```bash
git push origin xfusioncorp_cluster
```

> **Note:** This step may be optional depending on the task validator requirements.

---

## **Key Notes**

* **Do Not Modify Code:** The task explicitly requires creating the branch **without changing any files**.
* **Best Practice:** Creating feature branches allows developers to work on new features without affecting the stable `master` branch.
* **Collaboration:** Other team members can now pull and work on `xfusioncorp_cluster` independently.

---

## **Summary of Commands**

```bash
ssh natasha@ststor01
sudo -i
cd /usr/src/kodekloudrepos/cluster
git checkout master
git pull origin master
git checkout -b xfusioncorp_cluster
git branch
git push origin xfusioncorp_cluster
```

---

## **Outcome**

* A new branch `xfusioncorp_cluster` is created from `master`.
* The branch exists locally and remotely (if pushed).
* The `master` branch remains stable and unchanged.

---


