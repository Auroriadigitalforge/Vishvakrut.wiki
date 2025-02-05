
---

##  Libraries
```markdown
# Built-in Libraries

Vishvakrut comes with powerful built-in libraries:

## 1. Game Library

import game

player = game.Character("Hero")
player.move("left")


## 2. Game Development 

# Game Development in Vishvakrut

Vishvakrut is designed for 2D and 3D game development. It includes:

- **Prebuilt game objects**
- **Physics engine**
- **Character movement**
- **Collision detection**

## Creating a Simple Game
vishvakrut
import game

player = game.Character("Hero")
enemy = game.Character("Monster")

f(update()) :
    player.move("right")
    if player.collidesWith(enemy) :
        show("Game Over")

game.start(update)


##  3. Advanced Concepts

#  Advanced Concepts in Vishvakrut

###  1. Object-Oriented Programming (OOP)
vishvakrut
class Car :
    f(init(self, brand)) :
        self.brand = brand

    f(showBrand(self)) :
        show(self.brand)

myCar = Car("Tesla")
myCar.showBrand()

# Other Libraries are coming soon...