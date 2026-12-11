# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Experiment 7</title>
</head>
<body>
    <canvas id="myCanvas" width="300" height="300"
        style="border:1px solid black;">
    </canvas>

    <script>
        let canvas = document.getElementById("myCanvas");
        let ctx = canvas.getContext("2d");

        // Yellow face
        ctx.beginPath();
        ctx.arc(150, 150, 100, 0, 2*Math.PI);
        ctx.fillStyle = "yellow";
        ctx.fill();
        ctx.stroke();

        // Left eye
        ctx.beginPath();
        ctx.arc(115, 120, 10, 0, 2*Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Right eye
        ctx.beginPath();
        ctx.arc(185, 120, 10, 0, 2*Math.PI);
        ctx.fillStyle = "black";
        ctx.fill();

        // Smile
        ctx.beginPath();
        ctx.arc(150, 150, 50, 0, Math.PI);
        ctx.lineWidth = 5;
        ctx.stroke();
    </script>
</body>
</html>
```


## OUTPUT
<img width="1906" height="972" alt="image" src="https://github.com/user-attachments/assets/31c4b9c2-89a9-40f3-a985-a4083384e8bf" />



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
