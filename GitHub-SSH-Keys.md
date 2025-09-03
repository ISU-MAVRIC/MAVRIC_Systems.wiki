> [!TIP]
Alternatively, you can use GitHub for Desktop or the GitHub CLI to authenticate with OAuth.

# Clone the MAVRIC Repository

```bash
git clone https://github.com/ISU-MAVRIC/MAVRIC_Systems.git
```

```bash
git remote add origin https://github.com/ISU-MAVRIC/MAVRIC_Systems.git
```

Now enter the `MAVRIC_Systems` folder

```bash
cd MAVRIC_Systems
```

## Show Hidden files (Ubuntu)

Press  `ctrl + h` to show hidden folders

# Git Identification

Enter your name and email, as it appears on GitHub

```bash
git config --global user.email <your email>
```

```bash
git config --global user.name <your name>
```

```bash
git remote set-url origin git@github.com:ISU-MAVRIC/MAVRIC_Systems.git
```

# Generate SSH key

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add  ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Now add your SSH key to the MAVRIC repository
![Untitled](https://github.com/user-attachments/assets/56d22af9-7323-4e05-b909-3a7bd0e2b2e4)

