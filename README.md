# swe-sr-1-2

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

## Prompt

You are building an app and have to store data about user profiles. Each user profile is represented by an Object with an `id`, `username` and `password`. Below you will find two ways of grouping together these user objects, an array of objects and an object of objects:
```js
const usersArray = [
  {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
]

const usersObject = {
  Spongebob: {
    id: 214,
    username: 'Spongebob',
    password: 'dandelion'
  },
  Squidward: {
    id: 592,
    username: 'Squidward',
    password: 'clarinet'
  },
  Patrick: {
    id: 723,
    username: 'Patrick',
    password: 'whoareyoupeople???'
  }
}
```

Compare and contrast these two options. Which would _you_ choose and why? What are the tradeoffs of each container? Consider how the container you choose makes it easy / difficult to find a user, to iterate through the users, etc...

### Response

### Similarties
Both `usersArray` and `usersObject` store user objects. Each user object has an `id`, `username`, and `password`. Objects are **mutable**, so you can add, remove, or modify users data. The main difference between these two objects is how the data is accessed and arranged.

### Differences

##### `usersArray`
The `usersArray` stores multiple user objects. Each user can be acccessed by its index or searched using higher-order methods (e.g., `find()`, `filter()`) that match properties such as `id`, `username`, or `password`.

#### Access By Key
For example, to get the first user information from the the array:
```js
usersArray[0] // Spongebob
```

#### Search By Property
To find Patrick in the array by username:
```js
const patrick = usersArray.find(user => user.username === 'Patrick');
console.log(patrick);
```

#### Iterate All Usernames
To log all usernames from the array:
```js
usersArray.forEach(user => console.log(user.username));
```


---
##### `usersObject`
The `usersObject` is a nested object where the keys are the users' names (SpongeBob, Squidward, and Patrick) and each key stores that user's data. This allows you to access a user directly by their name, which is more quicker to access than searching through an array.

#### Access By Key
For example, suppose Patrick forgot his password and you want to retrieve his information. You can access it directly by his name:
```js
const patrickData = usersObject['Patrick'];
console.log(patrickData.password); // "whoareyoupeople???"
```

#### Search By Property
If you didn't know the key, but wanted to find Patrick by his username, you could search through all users:
```js
const patrickObjSearch = Object.values(usersObject).find(user => user.username === 'Patrick');
console.log(patrickObjSearch);
```

#### Iterate Over All Users
To see all usernames stored in the object, you can iterate through the users like this:
```js
Object.values(usersObject).forEach(user => console.log(user.username));
```

### What I Would Choose
Personally, I find `usersArray` easier to understand and work with when I need to work with all users, especially if I want to use higher-order methods. The tradeoff is that finding a specific user means searching through the array instead of accessing them directly by a key.

On the otherhand, `userObject` is better when I need to look up users by a its property such as their id, username, or password. It is more faster and more direct access using keys. However, objects don’t have a specific order. So if I want to go through all users, I need to use methods like `Object.values()` or `Object.keys()` to iterate over them.




