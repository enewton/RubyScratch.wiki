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