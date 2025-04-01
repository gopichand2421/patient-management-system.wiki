# Welcome to the patient-management-system wiki!
### PATIENT MANAGEMENT UI

React framework is used for User Interface. 

### Why React?
React is a popular JavaScript library for building user interfaces, favored for its efficiency, component-based architecture, and ability to create dynamic and interactive web applications

### How to integrate React with spring boot
For integrating react with spring we need use building tools like `MAVEN` or `GRADLE`. In this project we are using `GRADLE` as building tool with groovy language.
### Steps to follow for integrating React with spring boot:
1. Use gradle plugin `com.github.node-gradle.node` in build.gradle<br>
<img width="596" alt="image" src="https://github.com/user-attachments/assets/b6c80ed8-a1d8-4472-886b-d2f6043ee154" /><br>
2. We need to create three Groovy tasks for installing and building Javascript packages
> 1. installFrontend
> 2. buildFrontend
> 3. startFrontend
### Methods code:
```
// Install javascript packages --> command: npm install 
task installFrontend(type: NpmTask){
    description = 'Install frontend dependencies'
    workingDir = file("${project.projectDir}/src/main/frontend/patient-ui")
    group = 'build setup'
    args = ['install']
}

// Install javascript packages --> command: npm build 
task buildFrontend(type: NpmTask){
    description = 'Build frontend project'
    group = 'build'
    workingDir = file("${project.projectDir}/src/main/frontend/patient-ui")
    dependsOn installFrontend
    args = ['run', 'build']
}

// Install javascript packages --> command: npm start
task startFrontend(type: NpmTask) {
    description = 'Start frontend development server'
    group = 'build'
    dependsOn installFrontend
    args = ['start']
}
```
3. After creating react project under `src/main`. We need to run below commands for removing `static` from the path of js, css and assets in generated html

```
// --> This command will create webpack.config.js file under config folder
npm run eject

``` 
4. In [webpack.config.js](https://github.com/gopichand2421/patient-management-system/blob/main/patient-management-ui/src/main/frontend/patient-ui/config/webpack.config.js) remove static from the output directory for js, css and asests folders

5. Below changes need to done in package.json for creating static folder under resources
```
"scripts": {
    "start": "node scripts/start.js",
    "build": "node scripts/build.js && mv build ../../resources/static",
    "test": "node scripts/test.js"
  },
```