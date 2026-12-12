# linux-user-group-permission
Linux project to control department access using Users, Groups and Permissions (2770)

# Linux User & Group Permission System

A hands-on Linux project to control who can access what in a company using Users, Groups, and Permissions.

## 📌 Objective
Create a company folder structure where:
- Only IT staff can access IT folder
- Only Finance staff can access Finance folder
- Only HR staff can access HR folder
- No department can access another department's folder

## 🛠️ Tools Used
- Ubuntu Linux
- Terminal / Bash
- `useradd`, `groupadd`, `usermod`, `chown`, `chmod`

## 📂 Project Structure
/company
├── IT
├── Finance
└── HR

## 👥 Users & Groups Created

| Group | Users |
| :--- | :--- |
| IT | Otemu Abel, Sarah |
| Finance | John |
| HR | Mike |

Extra Admin account `Efeh` was also created for testing and later removed.

## ⚙️ Setup Commands

### 1. Create Groups
```bash
sudo groupadd IT
sudo groupadd Finance
sudo groupadd HR
### 2. Create Users
sudo useradd -m Sarah
sudo useradd -m John
sudo useradd -m Mike
sudo useradd -m otemu-abel
### 3. Add Users to Groups
sudo usermod -aG IT Sarah
sudo usermod -aG IT otemu-abel
sudo usermod -aG Finance John
sudo usermod -aG HR Mike

### 4. Create Folders & Set Permissions
sudo mkdir -p /company/IT
sudo mkdir -p /company/Finance
sudo mkdir -p /company/HR

sudo chown root:IT /company/IT
sudo chown root:Finance /company/Finance
sudo chown root:HR /company/HR

sudo chmod 2770 /company/IT
sudo chmod 2770 /company/Finance
sudo chmod 2770 /company/HR

sudo chmod 711 /company
> `2770` = SetGID + Owner & Group can read/write/execute, Others have no access.
> `711` on parent folder allows users to pass through `/company` without listing other folders.

## 🧪 Testing

Test 1: IT user tries to access Finance
su - Sarah
cd /company/Finance
# Result: Permission Denied ✅
Test 2: IT user tries to access IT
su - Sarah
cd /company/IT
# Result: Access Granted ✅
This proves Group Permissions are working correctly.

## 🐛 Problems Faced & Fixes

### 1. Users Could Not Enter Their Own Folder
Cause: Parent folder `/company` had no execute permission.
Fix:
sudo chmod 711 /company

### 2. Could Not Delete User `Efeh`
Cause: `Efeh` was only the Display Name. The real Linux username was `admin`, and Linux usernames are case-sensitive.
Fix:
sudo pkill -u admin
sudo userdel -r admin
id admin
# Result: no such user ✅
## 🧹 Cleanup
After testing, test users were removed, leaving only the main user:
sudo userdel -r Sarah
sudo userdel -r John
sudo userdel -r admin
Final login screen shows only *Otemu Abel*.

## 🎓 What I Learned
- Difference between Display Name and Username in Linux
- How SetGID (2770) works
- Why parent directory permission matters
- How to add users to groups with `usermod -aG`
- How to safely delete a user with `userdel -r`

## 👤 Author
*Otemu Abel*
