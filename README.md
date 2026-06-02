# Keeping track of expo

### 54.0.34
1. install
```bash
$ npx create-expo-app@latest my-app --template blank@sdk-54
mv my-app 54.0.34
cd 54.0.34
npx expo prebuild
```

2. commit
before that, remove last 2 lines in the `.gitignore` file


### 56.0.8
1. install
```bash
npx create-expo-app@latest my-app --template blank@sdk-56
mv my-app 56.0.8
cd 56.0.8
npx expo prebuild
```
2. commit
before that, remove last 2 lines in the `.gitignore` file

## Diff
1. see list of filed changed
```bash
diff -ruN --exclude=generated --exclude=res --exclude=ios/build --exclude=\*.lock --exclude=.gitignore --exclude=\*.md --exclude=LICENSE --exclude=assets --exclude=package-lock.json --exclude=node_modules --exclude=Pods --exclude=.expo --exclude=.git 54.0.34 56.0.8 | grep '\-\-\-'
```
2. see detailed changes
```bash
diff -ruN --exclude=android/app/src/main/res --exclude=ios/build --exclude=\*.lock --exclude=.gitignore --exclude=\*.md --exclude=LICENSE --exclude=assets --exclude=package-lock.json --exclude=node_modules --exclude=Pods --exclude=.expo --exclude=.git 54.0.34 56.0.8
```
