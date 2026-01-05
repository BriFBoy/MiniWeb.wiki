If you are creating a static website for use with MiniWeb there is some things you might want to know. Although it should be a drop in replacement you still might need to change the links to make the correct with the path.
## Links
When you are linking to different pages you will need to change the link path in the html. The link will need to be linking to the correct http path, NOT the path to the actual file.
```html
# Correct
<a href="/project">Project</a> 
# Incorrect
<a href="./project.html">Project</a> 
``` 
The ```/project``` links to the folder and the server will automatically add a ```/index.html``` to find the correct file. This makes the url in the browser clean since it doesn't add the ```/index.html``` to the path.
### Linking to help files
When linking to help files like css, js and images, you will need to link the the actual path to the file. All files needs to be linked to from the app or root directory. So if you link to a css file you write ```/css.css``` or if there it is in a different directory ```/dir/css.css```. NOTE that you cannot use relative paths when linking to files.  
## File Name
Since the links need to point to the directory the html file is inn, you might already have thought of this. All file will need to be in the Correct and called **index.html**. This is what the server looks for when a request is made. If you want to add a new page you just make a new directory and call the file/page **index.html**.
```
└── app/
    ├── index.html
    ├── contact/
    │   ├── index.html
    │   └── contact.css
    └── index.css
```
Each page need to have the name index.html. The rest of the files can have what ever name you want.