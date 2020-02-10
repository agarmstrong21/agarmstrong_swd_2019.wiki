## 23-10_BouncingBalls_Easy
[Portfolio Home Page](Home)
#### Problem Statement
![image](uploads/cb17950b1f2a1aee9eaa1e36ca91d5f6/image.png)
## User Documentation
BouncingBalls is a GUI that throws a ball across the window depending on the size. Once it hits an edge or wall, it will bounce back but in the opposite direction. This ball will stop and start whenever the mouse is clicked. This uses a thread to repaint the circle or ball every times it moves.

## Developer Documentation
BouncingBallDriver creates the GUI Window and starts up the BouncingBall Class. This class starts the thread and executes it. This class will also create the Ball object too. Ball Class will have a continuous while loop to move and repaint the circle once it is created. The moving method moves the ball in a direction depending on the sign of the velocity. The velocity sign will flip if the ball hits a ball, thus causing the ball to move positions in the opposite direction. Then once the positions are updated, the ball class will repaint the circle in the new position.

![image](https://class-git.engineering.uiowa.edu/swd2019/agarmstrong_swd/blob/master/oral_exam2/23-10_BouncingBalls_Easy/Diagram.PNG)

## Java Docs
The java documents are served from a local web server on this machine.  To start the web server, navigate to the directory immediately above where the source code is checked out (i.e. ~/git ) and then use "python -m SimpleHTTPServer" in that directory.

cd ~/git
python -m SimpleHTTPServer&

Note: if you are running python 3 (which you can check via opening a terminal and typing: python --version), then the command is:

python3 -m http.server


[Java Docs for 23-10_BouncingBalls_Easy](http://localhost:8000/agarmstrong_swd/oral_exam2/23-10_BouncingBalls_Easy/doc/package-summary.html)

## Source Code
[Source Code for 23-10_BouncingBalls_Easy](https://class-git.engineering.uiowa.edu/swd2019/agarmstrong_swd/tree/master/oral_exam2/23-10_BouncingBalls_Easy/src)
