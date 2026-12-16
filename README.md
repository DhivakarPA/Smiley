# Ex07 Smiley Drawing using HTML5 Canvas
## Date:09-12-2026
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
<html>
    <head>
        <title>SMILEYIMAGE</title>
        <style>
            body
            {
                display: flex;
                justify-content: center;
                align-items: center;
                min-height: 100vh;
                margin: 0;
            }
            canvas
            {
                border: 2px black solid;
                background-color: white;
            }
        </style>
    </head>
    <body>
        <canvas id="graph" height="450" width="380"></canvas>
        <script>
            var c = document.getElementById('graph');
            var ctx = c.getContext('2d');
            
            ctx.font = '24px Arial';
            ctx.fillStyle = 'blue';
            ctx.textAlign = 'center';
            ctx.fillText('DHIVAKAR P A', 190, 410);

            // Face
            ctx.beginPath();
            ctx.arc(190, 175, 75, 0, 2 * Math.PI);
            ctx.fillStyle = 'yellow';
            ctx.strokeStyle = 'black';
            ctx.lineWidth = 1.5;
            ctx.fill();
            ctx.stroke();

            // Left Eye
            ctx.beginPath();
            ctx.arc(165, 160, 6, 0, 2 * Math.PI);
            ctx.fillStyle = 'black';
            ctx.fill();

            // Right Eye
            ctx.beginPath();
            ctx.arc(215, 160, 6, 0, 2 * Math.PI);
            ctx.fillStyle = 'black';
            ctx.fill();

            // Smile
            ctx.beginPath();
            ctx.arc(190, 180, 40, 0.15 * Math.PI, 0.85 * Math.PI);
            ctx.strokeStyle = 'black';
            ctx.lineWidth = 1.5;
            ctx.stroke();
        </script>
    </body>
</html>
```


## OUTPUT

![alt text](image.png)

## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
