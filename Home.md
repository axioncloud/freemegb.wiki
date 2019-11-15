# The FreeMe!GB Wiki

## Multiple Languages

FreeMe!GB was originally developed using C++ and Qt. Due to the extreme complexity between C++ and the style I wanted to make this application I decided to turn to alternative languages and toolkits. I tried GTK+ and C++, but also decided I then wanted to use something unconventional. Thus is where I turned to Node.js and Electron.js. I tried to use Node.js and Electron.js but ran into the problem of reference variables/objects. I had to create messy, cluttered code in order to achieve the very same thing I was able to do in C++. Aside from that, I also was not enjoying the ability to run concurrent functions in Node.js with Electron.js easily. In order for me to do that, I would've had to completely rewrite the execution engine of the project.

### Node.js && Electron.js
The Node.js project is still in this repo and is under the branch lang/nodejs. Any further contributions will be made to this branch and only this branch.

### Go && GTK+
The current iteration of this project is in this repo under the branch lang/go. Any further contributions will be made to this branch and only this branch. It is planned to eventually move this over to a master branch, but as for now this will be fine.