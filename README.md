# Rock Paper Scissors

![A screenshot of Rock Paper Scissors. The background is dark. At the top is the title "✊ Rock ✋ Paper ✌️ Scissors," followed by an instruction stating that the first player to get five points wins, followed by a round number indicator reading "Round 12," followed by three buttons for Rock, Paper, and Scissors, with emojis for and names of items on them and corresponding keyboard keys below them, followed a results pane showing the final result of the game: 5 for Human and 4 for Computer, with the text "Game Won!" under the scores, as well as the final items chosen by human (rock) and computer (scissors). At the bottom is a Restart button with the Clockwise Top Semicircle Arrow emoji on its left ↷.](screenshot.png "Screenshot of Rock Paper Scissors")

A simple browser game of [Rock Paper Scissors](https://wikipedia.org/wiki/Rock_paper_scissors), written in JavaScript.

This project was created during my journey with [The Odin Project](https://theodinproject.com), initially as a console-based game with no graphical user interface (GUI), as a practice on some [JavaScript basics](https://theodinproject.com/paths/foundations/courses/foundations#javascript-basics), namely [variables and operators](https://theodinproject.com/lessons/foundations-variables-and-operators), [data types and conditionals](https://theodinproject.com/lessons/foundations-data-types-and-conditionals), and [function basics](https://theodinproject.com/lessons/foundations-function-basics), and as a way to reinforce my skills in [problem solving](https://theodinproject.com/lessons/foundations-problem-solving), [using the web browser developer tools](https://theodinproject.com/lessons/foundations-javascript-developer-tools), and [understanding errors](https://theodinproject.com/lessons/foundations-understanding-errors).

After learning [Document Object Model (DOM) Manipulation and Events in JavaScript](https://theodinproject.com/lessons/foundations-dom-manipulation-and-events) and [branching in Git](https://theodinproject.com/lessons/foundations-revisiting-rock-paper-scissors#using-branches), a graphical user interface (GUI) was developed in a feature branch before being merged into the main branch.

> [!NOTE]
> Despite being primarily a practice project, contributions are still welcome! You can try resolving any [issues](https://github.com/alikamel-dev/rock-paper-scissors/issues), or, if you think you have found one, feel free to [create an issue](https://github.com/alikamel-dev/rock-paper-scissors/issues/new) or solve it and [create a pull request](https://github.com/alikamel-dev/rock-paper-scissors/compare). Note that pull requests implementing features listed in [Upcoming features](#upcoming-features) will be rejected.

## Playing the game

You can play the game on its [GitHub Pages website](https://alikamel-dev.github.io/rock-paper-scissors).

>[!IMPORTANT]
> About supported devices and browsers:
>
> - The game is designed to be played in a 1920 × 1080 screen/window resolution. The website is not completely responsive, and is likely to produce worse visual results on smaller screen sizes, especially mobile phone screens, though this issue can be mitigated by loading the desktop version of the website.
> - The game is primarily developed for [Google Chrome](https://google.com/chrome). It should function properly in fairly new versions of major web browsers, though minor visual differences may arise.

> [!TIP]
> If you encounter an issue with the game, feel free to [create an issue](https://github.com/alikamel-dev/rock-paper-scissors/issues/new) or even solve it yourself and [create a pull request](https://github.com/alikamel-dev/rock-paper-scissors/compare).

If you like my project, please support me by starring [its repository on GitHub](https://github.com/alikamel-dev/rock-paper-scissors) and, if you are a fellow learner of The Odin Project, liking it on the project's [community solutions page](https://theodinproject.com/lessons/node-path-javascript-rock-paper-scissors/project_submissions).

### How to play

If you know how Rock Paper Scissors is played, you should be able to play this web version of it without much trouble — The following step-by-step guide is mostly for documentation purposes.

This web version of Rock Paper Scissors is a game between a human player and a computer player.

Each player must choose an _item_ out of three available items (_rock_, _paper_ and _scissors_) at the same time. The computer player chooses a random item at the same time the human player chooses an item. Each instance where the two players make their choices simultaneously is referred to as a _round_.

Rock beats Scissors, which in turn beats Paper, which in turn beats Rock. The player whose item beats that of the other _wins the round_ or _scores a point_. If both players choose the same item, neither player wins the round or scores a point.

The winner is the player who wins five rounds (scores five points) first. The game does not have an upper limit for the number of rounds, and it will only end once a player has reached the target number of points.

The game can only be restarted once the current game has been finished.

#### Controls

The game can be played using either a pointing device (such as a mouse), a touchscreen, or a keyboard.

##### Keyboard controls

| Function          | Key        |
|-------------------|------------|
| Choose _rock_     | `1` or `R` |
| Choose _paper_    | `2` or `P` |
| Choose _scissors_ | `3` or `S` |
| Restart game      | `Enter`    |

## Upcoming features

- [ ] Allow choosing the number of rounds and the number of points to be scored by either player before the game is concluded, as well as, choosing to make one of the two parameters unlimited.

- [ ] Show a table of stats after a game is finished.

### Fixes and improvements

- [ ] Improve accessibility and design.

- [ ] Optimize game for all viewport widths (from 320 to 1920 pixels). This includes removing keyboard prompts from tablet and mobile versions.

- [ ] Make restart button reset the game data without reloading the webpage.

## Design

The design of the project aims for a look that is both bold and video-gamey, but it is otherwise very basic.

[Improvements to the design](#fixes-and-improvements) are planned.

### Fonts

The game uses [Orbitron](https://fonts.google.com/specimen/Orbitron) as its sole font.

There is no dedicated font for emojis, leading to inconsistencies across operating systems.

### Colors

The game uses the following muted dark background and light text. The full details of colors are below:

| Type of item                                                     | Color                                                      |
|----------------------------------------------------------------- |------------------------------------------------------------|
| background                                                       | [`#1e1e1e`](https://colorhexa.com/1e1e1e)                  |
| text                                                             | [`#e0e0e0`](https://colorhexa.com/e0e0e0)                  |
| text (highlighted and in buttons except item buttons)            | [Goldenrod](https://wikipedia.org/wiki/Goldenrod_(color))  |
| text and border in Rock                                          | [Red](https://en.wikipedia.org/wiki/Red) (`#FF0000`)       |
| text and border in Paper                                         | [Yellow](https://en.wikipedia.org/wiki/Yellow) (`#FFFF00`) |
| text and border in Scissors                                      | [Green](https://en.wikipedia.org/wiki/Green) (`#00FF00`)   |

Background color of buttons is the same as text colors but with 20% opacity.

Goldenrod is also used as the border color, except in item buttons.

## Other Projects

Feel free to view my other projects on [my website](alikamel-dev.github.io/homepage).
