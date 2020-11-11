How do you win? 
avoid the falling objects
 

How do you lose? 

touch a falling object

How do you play the game/ controls? 

arrow keys

What sprites are involved?  

 falling objects and player

How does each sprite behave?  
if player comes into contact with falling object then respawn at bottom


What variables/ constants will you need?  

 var playerYpos, var playerXpos, const PLAYER_SIZE, 
 var playerXspeed, var playerYspeed

Update the sprite behavior to be pseudo code with conditions and vars  

 
 var canvas, canvasContext

        window.onload  function
            canvas  document.getElementById(gameCanvas
            canvasContext  canvas.getContext'2d'

            document.addEventListener 'keydown', keyPressed
            document.addEventListener 'keyup', keyReleased

            for var i  num. i  totalObjects; i++
                makeObjects
            

            setInterval mainloop, num./num.
        
        // player variables 
        var userName 

        while userName  || userName  null
            userName  prompt 'what is your name?
        

        var difficulty 

        while difficulty  'easy'  difficulty  'hard'
            difficulty = prompt'how hard do you want it easy or hard', 'easy'
         //loop ends


        // speed func
        if difficulty  'easy'
            gameSpeed = num.
         else 
            gameSpeed = num.
         //speed func ends


        // player vars
        var playerXpos = num.
        var playerYpos = num.
        const PLAYERSIZE = num.
        var playerXspeed = num.
        var playerYspeed = num.

        // key vars
        var upKeyPressed  false
        var downKeyPressed  false
        var leftKeyPressed  false
        var rightKeyPressed  false
        // key consts
        const UP_KEY = num.
        const DOWN_KEY = num.
        const LEFT_KEY = num.
        const RIGHT_KEY = num.
        // block var
        var blockXpos = num.
        var blockYpos = num.
        var BLOCK_SIZE = num.
        // block var ends

        // game var
        var player  new Image
        player.src  'player.png'
        var background  new Image
        background.src 
        //game var ends
        var objects 
        var totalObjects = num.
        var score = num.

            // function loop 
            function mainloop
                colorRect num., num., canvas.width, canvas.height, 'black' // bg
                drawImgs player, playerXpos, playerYpos, PLAYERSIZE, PLAYERSIZE
                // colorRect blockXpos, blockYpos, BLOCK_SIZE, BLOCK_SIZE, 'blue'
                drawText'score: num.px Arial', 'red'
                playerMove

                drawObjects
                moveObjects
             // loop end

        //func
        function keyPressed evt 
            if evt.keyCode  UP_KEY // move up
                upKeyPressed true
            
            if evt.keyCode  DOWN_KEY  // move down
                downKeyPressed true
            
            if evt.keyCode  LEFT_KEY  // move left
                leftKeyPressed true
            
            if evt.keyCode  RIGHT_KEY  // move right
                rightKeyPressed  true
            
         // end func

        function keyReleased(evt) {
            if evt.keyCode  UP_KEY
                upKeyPressed false
            
            if evt.keyCode  DOWN_KEY
                downKeyPressed  false
            
            if evt.keyCode  LEFT_KEY
                leftKeyPressed  false
            
            if evt.keyCode  RIGHT_KEY
                rightKeyPressed false
            
       
        // player function
        function playerMove

            if upKeyPressed  playerYpos  num. 
                collision
                if hit 
                    playerYpos = num.
                    playerXpos = num.
                else 
                    playerYpos  playerYspeed
                
            
            if rightKeyPressed playerXpos  PLAYERSIZE  canvas.width 
                collision
                if hit 
                    playerYpos = num.
                    playerXpos = num.
                 else 
                    playerXpos  playerXspeed
                
            
            if downKeyPressed  playerYpos  PLAYERSIZE  canvas.height 
                collision
                if hit 
                    playerYpos = num.
                    playerXpos = num.
                else 
                    playerYpos playerYspeed
                
           
            if leftKeyPressed  playerXpos  num.
                collision
                if hit 
                    playerYpos = num.
                    playerXpos = num.
                else 
                    playerXpos  playerXspeed;
                
            
       

        function makeObjects
            var size  Math.floor Math.random num.
            var oXpos  Math.floorMath.random  canvas.width  size
            var oYpos  num.  size
            var ySpeed Math.floorMath.random num.

            var object 
                oXpos oXpos
                oYpos oYpos
                size size
                ySpeed ySpeed
            

            objects.push object
        

        function drawObjects
            objects.forEach function obj, i, array
                colorRect obj.oXpos, obj.oYpos, obj.size, obj.size, 'blue'
        

        function moveObjects
            objects.forEachfunction obj, i, array 
                obj.oYpos  obj.ySpeed

                if obj.oYpos  canvas.height 
                    obj.oYpos = num. obj.size
                    obj.oXpos  Math.floorMath.random  canvas.width obj.size
                    obj.ySpeed  Math.floorMath.random (num.)
                    score
                    console.log score
                
                if playerXpos  PLAYERSIZE  obj.oXpos  playerXpos  obj.oXpos  obj.size  playerYpos  PLAYERSIZE  obj.oYpos  playerYpos  obj.oYpos  obj.size
                    playerYpos  canvas.height PLAYERSIZE
                
            
      

        var hit  false

        function collision
            if (playerXpos  PLAYERSIZE  blockXpos  playerXpos blockXpos BLOCK_SIZE
                playerYpos  PLAYERSIZE blockYpos  playerYpos  blockYpos BLOCK_SIZE) 
                hit true
             else 
                hit  false
            
     

        function colorRect
            canvasContext.fillStyle 
            canvasContext.fillRect
       

        function drawText
            canvasContext.font 
            canvasContext.fillStyle 
            canvasContext.fillText
        function drawImgs

 
