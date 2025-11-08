# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

## findIndex()

```findIndex()``` find the **index of an element** that pass the **conditon** given. This method is good when trying to find an element under a condition, it can even checks through objects.

## indexOf()

```indexOf()``` find the **index of a specific element** in an array, you can even chose the **starting index**. This method is good for when you know the exact value your looking for, It mostly use for checking for a value that is known through basic array

## When you each method

For when you want to find a specific value in a array, use indexOf().

```js
const array = [4,5,6,7,8,9,4]

console.log(array.indexOf(4)) // Output 0
console.log(array.indexOf(4 , 2)) // Output 6
```

For when you want to find a value that pass certain conditions, use findIndex()

```js
const array = [1,2,3,4,5]

const twenty = (element) => element * 4 === 20; // condition

console.log(array.findIndex(twenty)) // Output 4
```
