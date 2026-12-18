# Ex07 Smiley Drawing using HTML5 Canvas
## Date:05-12-2026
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
    <title>HAPPY FACE</title>
<body>
    <canvas id="circle" width="800" height="700"
        style="border:10px solid skyblue;">
    </canvas>
    <script>
        var c=document.getElementById("circle");
        var ctx=c.getContext("2d");

        ctx.beginPath();
        ctx.arc(400,350,240,0,2 * Math.PI);
        ctx.fillStyle="orange";
        ctx.fill();
        ctx.strokeStyle="brown";
        ctx.lineWidth = 5;
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(315,280,25,0, 2 * Math.PI);
        ctx.fillStyle="darkblue";
        ctx.fill();
        ctx.strokeStyle="black";
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(485,280,25,0,2 * Math.PI);
        ctx.fillStyle="darkblue";
        ctx.fill();
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(400,330,150,0.15 * Math.PI,0.85 * Math.PI);
        ctx.strokeStyle="black";
        ctx.lineWidth=6;
        ctx.stroke();

        ctx.font="bold 23px Arial";
        ctx.fillStyle = "navy";
        ctx.fillText("SRINIVAS (26013799)",20,680);
    </script>

</body>
</html>
```


## OUTPUT
![alt text](image.png)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
