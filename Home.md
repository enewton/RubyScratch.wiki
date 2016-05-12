Welcome to the RubyScratch wiki!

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
    game.sprites["ball"] = Sprite.new(game)
    game.sprites["ball"].switch_costume_to('costume1')
    game.green_flag
