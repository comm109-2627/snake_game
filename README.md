# Python Snake Game

Go to `https://pypad.dev/v0.4.1-rc.21/?features=view-as-app`

Click to add a cell then paste the code below into it: 

```python
import curses
import numpy as np

#########################################################

def array_to_str(myarray):
    array_str = ""
    for row in myarray:
        array_str += "".join(row) + "\n"
    return array_str

def draw(game_dict, x, y, obj ):
    board = game_dict['board']
    h = game_dict['h']
    w = game_dict['w']
    try:
        obj=str(obj)
    except:
        return
    i = ((h-1)-y)%h
    j = x%w
    for line in obj.split('\n'):
        for idx in range(len(line)):
            board[i,(j+idx)%w] = line[idx]
        i = (i+1)%h

def get(game_dict, x, y ):
    board = game_dict['board']
    h = game_dict['h']
    w = game_dict['w']
    i = ((h-1)-y)%h
    j = x%w
    return(str(board[i,j]))

def print_game(game_dict):
    board = game_dict['board']
    print(array_to_str(board))

def render_game(game_dict):
    scr = game_dict['scr']
    board = game_dict['board']
    scr.erase()
    scr.addstr(0, 0, array_to_str(board))
    scr.refresh()

def wait_and_collect_keys(game_dict):
    scr = game_dict['scr']
    tick_ms = game_dict['tick_ms']
    curses.curs_set(0)
    scr.keypad(True)
    names = {curses.KEY_UP: 'UP', 
             curses.KEY_DOWN: 'DOWN', 
             curses.KEY_LEFT: 'LEFT', 
             curses.KEY_RIGHT: 'RIGHT'}   
    keys = []
    scr.timeout(tick_ms)
    k = scr.getch()                    
    scr.timeout(0)
    while k != -1: 
        keys.append(names.get(k) or (chr(k) if 0 <= k < 256 else '?'))
        k = scr.getch()
    return keys

#############################################################

def draw_hline(game_dict, x_start, x_end, y, marker="x"):
    for x in range(x_start, x_end + 1 ):
        draw(game_dict, x, y, marker)


def draw_vline(game_dict, y_start, y_end, x, marker="x"):
    for y in range(y_start, y_end + 1 ):
        draw(game_dict, x, y, marker)


def draw_box(game_dict,   x1, x2, y1, y2, marker="x"):
    draw_hline(game_dict, x1, x2, y1, marker)
    draw_hline(game_dict, x1, x2, y2, marker)
    draw_vline(game_dict, y1, y2, x1, marker)
    draw_vline(game_dict, y1, y2, x2, marker)
    return


def draw_snake(game_dict, snake):
    head = snake['head']
    body = snake['body']
    
    draw(game_dict, head[0], head[1], '@')
    
    for item in body:
        draw(game_dict, body[0], body[1], 'o')

#####################################################

def init_game():
    game_dict = {}
    
    WIDTH = 51   # board runs from x=0 to y=50
    HEIGHT = 21  # board runs from y=0 to y=20
    
    game_dict['h'] = HEIGHT
    game_dict['w'] = WIDTH
    game_dict['board'] = np.full((HEIGHT,WIDTH)," ")
    game_dict['tick_ms'] = 150
    
    snake = {}
    snake['head'] = [5,5]
    snake['body'] = []
    snake['alive'] = True
    snake['dir'] = 'LEFT'
    
    game_dict['snake'] = snake
    
    return game_dict

def build_board(game_dict):
    board = game_dict['board']
    h = game_dict['h']
    w = game_dict['w']
    snake = game_dict['snake']
    board[:,:] = " "
    draw_box(game_dict, 0, 49, 2, 19, "." )
    draw_hline(game_dict,10,40,10,".")    
    draw(game_dict, 20, 20, "SNAKE GAME")
    draw_snake(game_dict, snake)

    
game_dict = init_game()
build_board(game_dict)
print_game(game_dict)
```

Look though the code. 

**What do you recognise from yesterday's starter code?**

**What has changed?**

**Can you alter the game title?**

**Can you change the "maze" drawn for the snake to go round (so it is a vertical instead of horizontal barrier)?**

**Can you move the starting position of the snake head?**


Copy this code and paste it to replace the last three lines, then run to see the game loop:

```
def step(game_dict, keys):
    board = game_dict['board']
    h = game_dict['h']
    w = game_dict['w']
    snake = game_dict['snake']
    head = snake['head']
    
    for key in keys:
        if key in [ "UP", "DOWN", "LEFT", "RIGHT" ]:
            snake['dir'] = key

    snake_x = head[0]
    snake_y = head[1]
    
    # START OF GAME UPDATES
    
    

    # END OF GAME UPDATES
    
    # draw board
    build_board(game_dict)
    
    # draw on info
    draw(game_dict, 0, 0, sprite)   
    draw(game_dict, 7, 0, keys)   

    return 


game_dict = init_game()

def run(scr):
    game_dict['scr'] = scr
    
    while True:
        keys = wait_and_collect_keys(game_dict) # wait 150ms for key presses
        if 'q' in keys:
            return
            
        step(game_dict, keys)
            
        render_game(game_dict)

curses.wrapper(run)
```
