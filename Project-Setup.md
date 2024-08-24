
These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

## Prerequisites
Make sure you have the following installed:

[Node.js](https://nodejs.org/) (version 14.x or above)
[npm](https://www.npmjs.com/) (version 6.x or above)
## Installation
Clone the repository:

```
git clone https://github.com/aebel-shajan/connect-cards.git
```


## Frontend 
### Setup
Navigate to the frontend directory:

```
cd Bright-Task/bright-tasks-frontend
```

Install the dependencies:
```
npm install
```

Prepare the pre-commit hooks:
```
npm prepare
```

### Development

Make changes to the code. Remember:
* reused components go in `src/components`.
* page specific components go in `src/pages/pageName/componentName`.

Run the dev server:
```
npm run dev
```

Test if code passes precommit hooks:
```
npm run pre-commit
```
If not then you have to fix the warnings given in the console.







