- Install yarn ([See more](https://yarnpkg.com/en/docs/install))
```
brew install yarn
```
- Frontend build
```
yarn run build
```
or
```
yarn run watch
```
- Create DB user
```
CREATE USER lassi PASSWORD 'lassi';
ALTER ROLE lassi WITH CREATEDB;
```