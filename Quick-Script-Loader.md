Now you can quickly load any script right off then notification icon menu.

![image](https://user-images.githubusercontent.com/3355654/66711510-0399f280-ed53-11e9-9218-6e9f6f440d09.png)

The quick loader will display all scripts in real sub-folders, and "virtual" sub-folders. The "virtual" folders are defined in twxp.cfg:
```
[QuickLoad]
1_=Xide Pack1
2_=Xide Pack2
ep_=ElderProphit
...
z_=Zed / Archie
```

Feel free to add your own prefixes to create additional directories. The menu displayed above is showing the "virtual" directory "Xide Pack2" which contains any files beginning with "2_". Any files that are not in a defined directory will show up under Misc. Any files starting with a double underscore "__" will be placed in the "_Favorites" virtual directory.