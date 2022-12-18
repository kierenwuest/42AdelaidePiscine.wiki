# Campus

## iMacs
The 42 school in Adelaide has got fantastic high-end desktop iMacs for students to use. The iMas are setup with profiles that follow from machine to machine. Although many of the standard system setting will not be perfectly useful for an individuals preferences. For someone that is a not a Mac user there is a steep learning curve to use the system tools and setup the machine to make it a productive machine for the user. The school profile is not too bad but can be problematic, again especially for a non iMac user. I would recommend familiarising with MacOS prior to starting the Piscine and even then (as I did) I spent approx 30% of my time in the first 2 weeks wrestling with the new OS and machine setup.

Issues:
* The Apple mice provided have a touchy scroll wheel and single top button type. (not intuitive for Windows people) 
* The mouse profile that is set on the machine, inverts the mouse scroll direction and the movement speed is very slow. When logging out and back in again the changes in mouse setting keep reverting, and each login to the same or new machine, requires reconfig of this system setting.
* The mouse does not work on the desk and the mouse pads are worn and curled which do not allow a good control experience

* Default program open. 
Some of the defaults for programs need to be set up. The chrome browser can be a bit finicky and freeze up on some web pages.

* Bluetooth is enabled on the machines, you can bring your own Bluetooth keyboard and mouse, or even a wired set. Bluetooth keyboard and mouse is particularly troublesome when doing exams. Exams have their own profiles and very limited applications are available. The ability to use my Bluetooth mouse and keyboard didn't work for me at all.

* There is no sudo command allowed so installing some plug-in manager software like homebrew that requires this is not allowed.

***
# Vim
The idea here is that using Vim, is an editor which is built into terminal and this is also available during the exam. Although previously I was used to using VS. Code and all of the comfortable quality of life tools that can be plugged into it. This was a motivation to understand Vim and start getting familiar with the unique key commands to navigate it as a code editor. Eventually using them become second nature and it is an effective code editor for C.
Vim can be configured, in a .vimrc file, found in the uses home directory. Certain preferences are retained when opening and closing the program. This is what I used below.

`syntax on` 

Essential for reading code

`set tabstop=4` 

`set shiftwidth=4`

`set softtabstop=4`

`set autoindent`

`set smartindent`

These manage indentation

`set number`

This shows numbered lines

`Set mouse=n`

This allows mouse interaction of the cursor

`set list`

`set listchars=space:·`

`set listchars+=tab:--_`

`hi SpecialKey ctermfg=DarkGray guifg=DarkGray`

These show whitespaces and the listchars define what to show them as and what colour to make them

`set ruler`

`set colorcolumn=80`

These show a 80 char column in red to warn you when going too long in code lines, for Norminette.

`colorscheme slate`

`set background=dark`

I like these colour settings

`set showmatch`

`hi MatchParen cterm=bold ctermbg=none ctermfg=magenta`

These highlight matching parenthesis in a easier to look at format. 

***
# VS Code
VS code is able to be used, and many students were using it. The drawback to using VS code is that when it comes to using Vim it will be unfamiliar. I spent the time to familiarise with vim as I can always go back to the VScode when I'm not in the school.

***
# Git
Git his crucial for the managing of submission of projects. For the subjects and for the exam. Understanding the essential get commands is imperative. There is not any merging of branches as each project is for the individual student, everything gets cloned and pushed into the main branch for that project. I found that I would utilise the most:
`git clone.`

`git status`

`git add .`

`git commit -m "commit comment"`

`git push`

`git log`

`git ls-files`

`git pull / git fetch`

.gitignore file

Understanding the `HEAD->master` and `origin/master` concepts.

With a good understanding of these commands the piscine will go swimmingly.

***
# 42 Intranet
The internet is a good source for all information regarding the content of subjects, the students in the scene and their projects, and all the information you need to know to self-serve operations throughout the piscine. It's worth taking time to explore all the pages and how they interlink through scores, other students submissions for evaluations and being evaluated.

For each team that students get assigned to there is a leaderboard of points per team and per student. There is not a leaderboard for the students overall, and I think that would be a good idea. A higher proportion of points are awarded for students that evaluate others, as opposed to submitting and getting high marks on subjects (even though subjects can score a little bit higher on occasion).

***
# Remote
It is possible to work on subjects at home remotely. 
To do this, an SSH key will have to be set up separately in the internet, and authenticated through your home machine for Git.
For me this was on a windows machine which proved to be quite difficult. But with some persistence I was able to get things happening.
For a windows machine, you will need to install WSL and Ubuntu. I already had get bash installed on my machine and use that for all of my git interactions.
There is a particularly tricky situation that I came up against in relation to set up of the SSH key.

***
# Discord
At the Adelaide Piscine all of the student and faculty communications primarily went through discord. Next to no email communications which is great and a great management and set up of the discord server.

***
# GitHub
Some students have github profiles, and other students are fairly new to code and don't have them set up. Previous students have got their piscine code on GitHub, the temptation is there too look at the code that other students have done in other 42 locations (as I have uploaded my code here to my repository). Although I suggest working through the code problems as best you can without referring to others code.
And saying that when I found myself at an impasse that I could not find help for from others or online, searching on GitHub for solutions that others have done helped for a particular syntax or use of a method. I personally did this. Only if I could make sure that I understood what that line of code was doing so that I could explain it in the defence.

***
# Terminal/iTerm2
Using the terminal is quite prolific in the piscine. It's recommended to find and learn as many shortcuts to navigate terminal like a whizz, and take the time to get proficient with.

***
# PythonTutor
Python tutor is a online tool that can be used with a setting change for the C language. This handy web application can receive pasted code and the code is then compiled and visualised on the screen. Many students utilise this tool to great learning effect, to see the code functioning line by line. This helps to understand things like increment, a variables in loops, pointers, arrays, and the memory of the stack and heap.

***
# ChatGPT
Although I came across this as the piscine was ending I tried playing with it after my piscine. It is very useful when used as a virtual tutor. The temptation is there for people to use it to write code, although this is possible already in seeing other peoples code on GitHub. Essentially students need to be able to defend and describe the code to show they understand it. ChatGPT will be an essential development tool into the future and will help productivity and capability for production developers in a revolutionary way. Those that rely on it without learning from it will not grow.
