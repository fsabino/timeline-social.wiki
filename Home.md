# Welcome to the timeline-social wiki!

Timeline Social uses AngularJS 1.4 as HTML renderer with Bootstrap and Meteor 3 as backend.


## Meteor packages
```
accounts-password               Password support for accounts
angular                         Everything you need to use AngularJS in your Meteor app
angular:angular-mocks           AngularJS (official) release
cwaring:modernizr               Modernizr 3.x packaged for Meteor
dotansimha:accounts-ui-angular  AngularJS wrapper for Meteor's Account-UI package
es5-shim                        Shims and polyfills to improve ECMAScript 5 support
jquery                          Manipulate the DOM using CSS selectors
meteor-base                     Packages that every Meteor app needs
mobile-experience               Packages for a great mobile user experience
mongo                           Adaptor for using MongoDB and Minimongo over DDP
reywood:publish-composite       Publish a set of related documents from multiple collections
session                         Session variable
standard-minifiers              Standard minifiers used with Meteor apps by default.
tracker                         Dependency tracker to allow reactive callbacks
twbs:bootstrap                  The most popular front-end framework
urigo:angular-blaze-template    Include Blaze templates in your angular-meteor applications
```

## Collections
We have 3 collections so far.
* users
* relationships
* posts

All simple collections.

### Users
The users collections is from the account-ui package from meteor which is a ready-to-go user management

### Relationships
This is a really simple collection. It has two fields only. follower and followed.
follower gets the id from the follower user (the one that clicked follow) and followed is the referece for which user.
This is a sample data:

```json
{
    "_id": "BiNFLg32FZrfn6mJ9",
    "follower": "yBcSf3coodh5vSAkN",
    "followed": "4asPdmqbSc4Gxxjdm"
}
```

### Posts
Posts collection holds info like so:

```json
{
    "_id": "wJJqEuLjXEfdjofRq",
    "text": "This is a test",
    "createdAt": "2015-12-07T00:58:29.316Z",
    "owner": "4asPdmqbSc4Gxxjdm",
    "username": "sabino",
    "private": false
}
```