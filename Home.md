Welcome to the RubyScratch wiki

For now learn by example. This is very early days and will change!!!

# Examples
## 1a Empty Stage

    require 'scrit'

    game = Itchy.new
    game.green_flag`

## 1b Stage Backdrop

    require 'scrit'

    game = Itchy.new
    game.stage.switch_backdrop_to('party')
    game.green_flag`

## 2 Sprite

    require 'scrit'

    game = Itchy.new
    game.sprites["cat"] = Sprite.new(:costumes => ['costume1', 'costume2'])
    game.sprites["cat"].switch_costume_to('costume2')
    game.green_flag

## 3 Spinning

    require 'scrit'

    class Scratchy < Sprite
      def init
        @costumes = ['costume1', 'costume2']
      end
  
      def script
        turn_left(1)
      end
    end

    game = Itchy.new
    game.sprites["cat"] = Scratchy.new()
    game.green_flag

## 4 Bouncing Ball

    require 'scrit'

    class Ball < Sprite
      def init
        @costumes = ['beachball']
        @speed = 5
        @x_vel = @speed
        @y_vel = @speed
      end
  
      def script
        @x += @x_vel
        if touching_left
          @x_vel = @speed
        elsif touching_right
          @x_vel = -@speed
        end
    
        @y += @y_vel
        if touching_bottom
          @y_vel = @speed
        elsif touching_top
          @y_vel = -@speed
        end
      end
    end

    game = Itchy.new
    game.stage.switch_backdrop_to("xy-grid")
    game.sprites["ball"] = Ball.new()
    game.green_flag
