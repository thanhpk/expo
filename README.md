# Keeping Track of Expo

## 54.0.34

1. Install:

```bash
npx create-expo-app@latest my-app --template blank@sdk-54
mv my-app 54.0.34
cd 54.0.34
npx expo prebuild
```

2. Commit:

Before committing, remove the last two lines from the `.gitignore` file.

## 56.0.8

1. Install:

```bash
npx create-expo-app@latest my-app --template blank@sdk-56
mv my-app 56.0.8
cd 56.0.8
npx expo prebuild
```

2. Commit:

Before committing, remove the last two lines from the `.gitignore` file.

## Diff

1. See the list of files changed:

```bash
diff -ruN --exclude=generated --exclude=res --exclude=ios/build --exclude=\*.lock --exclude=.gitignore --exclude=\*.md --exclude=LICENSE --exclude=assets --exclude=package-lock.json --exclude=node_modules --exclude=Pods --exclude=.expo --exclude=.git --color=always 54.0.34 56.0.8 | grep '^--- '
```

2. See detailed changes:

```bash
diff -ruN --exclude=generated --exclude=res --exclude=ios/build --exclude=\*.lock --exclude=.gitignore --exclude=\*.md --exclude=LICENSE --exclude=assets --exclude=package-lock.json --exclude=node_modules --exclude=Pods --exclude=.expo --exclude=.git --color=always 54.0.34 56.0.8
```
