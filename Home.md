Welcome to the SSAO-Visual-Studio wiki!

# Gallery

![](https://github.com/emiliomm/SSAO-Visual-Studio/blob/master/Images/snip_20171001195435.png)
![](https://github.com/emiliomm/SSAO-Visual-Studio/blob/master/Images/snip_20171001195455.png)
![](https://github.com/emiliomm/SSAO-Visual-Studio/blob/master/Images/snip_20171001195509.png)

# Execute

You need the libraries freeglut, glew and glm. You can download the necessary files in the project, just unzip the file named LibrariesNeeded.zip in the root of the project.
To execute the project go to the folder Debug on the root of the project and execute SSAO.exe.

# Compile

To compile the project you need Visual Studio 2013 or newer.
You need the libraries freeglut, glew and glm. If you don't have it, see the above section for details.
Finally, just open the solution with Visual Studio and compile.

# Controls

Controls:
Left click with mouse movement to rotate the camera in the scene.
Key '0': View the scene with ilumination and without SSAO and blur.
Key '1': View the scene with SSAO and blur.
Key '2': View the position buffer.
Key '3': View the normal buffer.
Key '4': View the diffusse buffer.
Key '5': View the scene with SSAO and without blur.
Key '6': View the scene with SSAO, blur and without ilumination.

Select mode with the keys below and press the keys '+'/'Z' or '-'/'X' to change the selected parameter value.
Key 'R': Change the radius SSAO.
Key 'B': Change bias SSAO.
Key 'P': Change power SSAO.
Key 'K': Change kernel size.
Key 'N': Change texture size.
Key 'E': Change the parametres to the default ones.
Key 'Q': Exit.
Key 'A': Move the camera automatically.

