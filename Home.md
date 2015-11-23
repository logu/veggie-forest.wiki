Overall, the project had a lot of turnover and doesn't had a proper architecture. And there are several teams working on the same codebase. So, the final result is an application which is hardly maintainable and which may produce bugs for each modifications.

The purpose of this study is to look for a way to find an ideal architecture for a large scale web app that makes heavy use of REST API.
It will try to bring to the codebase an application level structure by applying a structural pattern and a bunch of behavioral patterns to help structure the business logic. 

There is no questions about JavaScript MVC architectures, they are standard when creating large scale web app. MVC only helps to separate reponsibilities of a low level logics. It provides a separation between the data and visualization, but it doesn't have a concept for coordination among an application's modules.


# Environment / technical stack


### Javascript libraries
- MV* library ```Backbone``` 
- A collection of common design pattern applied with Backbone: ```Marionette``` 

### Dependencies management: 
- Package manager: ```npm```
- Dependency manager: ```browserify```

### Build system
- Tasker: ```gulp```

### Test 
- Test runner: ```Karma```
- Test framework: ```Mocha```
- Assertion library: ```Chai```
- Test spies, stubs and mocks: ```SinonJS```
- Code coverage: ```Istanbul```

# Structural level 

As the application get larger and larger, it’s important to decouple the various functional areas. Decoupling them allows a greater flexibility by letting each functional chunk to be changed, without affecting the other areas. This is where structural patterns play a critical role. The structural patterns are concerned with how classes and objects are composed to form larger structures. 
There are quite a few (Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy)

**The composite architecture seems to fit the best with the chosen technical stack.**

![Global architecture](https://cloud.githubusercontent.com/assets/1543609/11334585/52dfcac2-91d6-11e5-8518-bf6b5837dbed.png)
