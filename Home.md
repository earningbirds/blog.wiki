# Getting started

## Set up

1. Clone project
```
$ git clone https://github.com/earningbirds/blog.git
```

2. Install node packages
```
$ cd ${PROJECT_DIR}
$ npm install
```

If you are using yarn, use `yarn install` instead of `npm install`

3. Test the project is successfully setup

```
$ npm run develop
```

Same as installing node package, if you are using yarn, you can use `yarn start` instead of `npm run develop`.

## Create a new post

1. Create a new post
```
$ npm run post
```

2. Choice category and set title.

```
> [[ CREATE NEW CATEGORY ]]
...
```

if the post is successfully created, the post will be located to `${PROJECT_DIR}/content/blog/${CATEGORY}/`


3. Write your post!

## Collaborating Guide

1. Keep up to date master branch 

```
$ git pull origin master
```

2. Create a new branch from master branch
```
$ git branch {YOUR_NAME}/{FEATURE_NAME} master
```

3. Move to the branch

```
$ git checkout {YOUR_NAME}/{FEATURE_NAME}
```

4. Write your post

5. Commit and Push from the branch

```
$ git add *
$ git commit -m "Some text"
$ git push -u orign {YOUR_NAME}/{FEATURE_NAME}
```