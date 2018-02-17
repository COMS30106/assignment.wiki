# COMS30106 main assignment #
## Setting up ##
1. You need the latest version of [this coursework](https://github.com/coms30106/assignment/releases/latest).
2. You need a fairly up to date version of [SWI-Prolog](http://www.swi-prolog.org/download/stable).
3. You need to be connected to the internet.
4. There is a library file for each part of this assignment in the `ailp/library` directory. Each assignment library `assignmentN_library.pl` (where N is assignment number) holds the functions you will use. YOU SHOULD NOT CHANGE THIS FILE.

## Running an assignment ##
1. Change directory to the root folder (i.e. one that contains this *readme.md*).
2. Update your **candidate number** (this is **neither** your *user id* nor your *student number* but a five-digit number that you can find on your SAFE profile page) in the `assignmentN_12345.pl` filename and `candidate_number/1` predicate in this file. <font color="red"><b>This is part of the assignment spec and hence failure to adhere to this will lose you marks!</b></font>
2. Start the assignment (if this doesn't work try `chmod +x asilp.pl` first) with `./ailp.pl assignmentN`:
    * `./ailp.pl assignment1` to start assignment1,
    * `./ailp.pl assignment2` to start assignment2.
3. The file with your answers, e.g. `assignment1_12345.pl`, will be consulted automatically.
4. Start solving the assignment.
    * To start the web server type command `start.`. This will give you an option to open a browser. Press Enter or type `Y`.
    * Go to the web browser and press the *Run* button.
    * To start with a fresh board type:
        - `reset.` for assignment 1, or
        - `join_game(A).`, `reset_game.` and finally `start_game.` for assignment 2.
    * To stop the web server type command `stop.`.
    * Don't forget to use `make.` and `reset.` or `reset_game.` when you have made changes to the code.

## Important notes ##
* Place all your code in the designated `assignmentN_12345.pl` file.
* Do **not** change the library files unless otherwise instructed.
* Do not use `start/0`, `stop/0`, `reset/0`, `join_game/1`, `reset_game/0` and `start_game/0` predicates in your answers.
* In your answers you can only use predicates from the *library* which are exported in the module definition (see the list below).

| Assignment 1            | Assignment 2 -- part 1, 3 and 4 | Assignment 2 -- part 2    |
| ----------------------- | ------------------------------- | ------------------------- |
| `ailp_show_move/2`      | `map_adjacent/3`                | `wp/1`                    |
| `ailp_start_position/1` | `map_distance/3`                | `wp/2`                    |
| `ailp_show_complete/0`  | `shell/0`                       | `wt_link/2`               |
| `ailp_grid_size/1`      | `say/2`                         | `actor/1`                 |
| `complete/1`            | `query_world/2`                 | `link/1`                  |
| `new_pos/3`             | `possible_query/2`              | `init_identity/0`         |
| `m/1`                   | `my_agent/1`                    | `test/0`                  |
| `next/1`                | <del>`start/0`</del>            | `agent_ask_oracle/4`      |
| <del>`start/0`</del>    | <del>`stop/0`</del>             |                           |
| <del>`stop/0`</del>     | <del>`join_game/1`</del>        |                           |
| <del>`reset/0`</del>    | <del>`reset_game/0`</del>       |                           |
| `toggle_switch/1`       | <del>`start_game/0`</del>       |                           |
| `get_switch/2`          | <del>`leave_game/0`</del>       |                           |

<font color="red"><b>Failure to comply with this will result in losing marks!</b></font>