# Python for Absolute Beginners: Your First Program | PYTHON Full Course #1

- 原链接：https://www.youtube.com/watch?v=PuwgoF9Iwzk
- 时间：2026-11-30
- 分类：编程入门
- 板块：每日 YouTube 推送

## 概括

零基础第一课：程序就是让电脑按顺序执行的指令清单，就像泡茶的菜谱。先装 Python 3.15 和 VS Code（都免费），写第一个程序 hello.py：print("Hello, world!")，再用 5 行代码做一块咖啡馆欢迎板。重点讲了 3 个故意犯的错：Print 大写会报 NameError、缺引号会报 SyntaxError、缺括号也会报 SyntaxError；看报错先读最后一行，再看行号，查拼写、大小写、引号和括号。课后练习：打印自己的名字、三行自我介绍、用星号给名字画个框。

推送日期：2026-11-30 第 8 条

## 要点

- 程序就是指令清单，电脑从上往下按顺序执行
- 先装 Python 3.15 和 VS Code，两个都免费
- 第一个程序：print("Hello, world!")，再用 5 行代码做咖啡馆欢迎板
- print 是函数，括号里是内容，引号里的文字叫字符串
- 3 个常见错：Print 大写报 NameError；缺引号、缺括号报 SyntaxError
- 看报错先读最后一行，再看行号，查拼写、大小写、引号和括号

## 全文转写稿

0:00 Welcome to the Python full course. In this first lesson, we're going to write your very first program. And I promise, it's going to be easier than you think.
0:10 So, what is a program? A program is just a list of instructions that tells a computer what to do. It's like a recipe. When you follow a recipe to make tea, you follow the steps in order. And a program works the same way.
0:22 The computer reads your instructions from top to bottom, and it does exactly what you tell it to do. Nothing more, nothing less.
0:30 So, let's write your first program. But first, we need to install Python. Python is free, and you can download it from python.org.
0:40 In this course, we're using Python 3.15. Once you've installed Python, you also need a code editor. I recommend Visual Studio Code, or VS Code for short. It's also free.
0:52 Now, let's create a file called hello.py. The .py extension tells the computer that this is a Python file.
1:00 In this file, we're going to write one line of code: print("Hello, world!")
1:10 Now, let's break this down. print is a function. A function is like a machine that does something for you. In this case, the print function prints text to the screen.
1:20 The text inside the parentheses is what gets printed. And the text is inside quotation marks. In Python, text inside quotation marks is called a string.
1:30 So, when you run this program, the computer will print "Hello, world!" to the screen. That's it. You've just written your first program.
1:40 Now, let's do something a bit more fun. Let's create a welcome board for a cafe. We're going to print 5 lines of text.
1:50 print("Welcome to the Cozy Cafe!")
1:55 print("Today's Special: Cappuccino")
2:00 print("Fresh Pastries Available")
2:05 print("Open 7 AM to 7 PM")
2:10 print("Have a great day!")
2:15 When you run this program, it will print all 5 lines, one after another. And that's how programs work. They execute instructions from top to bottom.
2:25 Now, let's talk about errors. Errors are a normal part of programming. Even experienced programmers make errors all the time.
2:35 And I'm going to show you 3 common errors that beginners make, so you can recognize them and fix them.
2:45 The first error is a NameError. This happens when you use a name that Python doesn't recognize. For example, if you write Print with a capital P instead of print with a lowercase p, Python will say "NameError: name 'Print' is not defined."
3:00 The reason is that Python is case-sensitive. print and Print are two different things. print is a built-in function, but Print is not.
3:10 The second error is a SyntaxError. This happens when you write code that Python can't understand. For example, if you forget the closing quotation mark, like this: print("Hello, world!)
3:25 Python will say "SyntaxError: unterminated string literal." That means you started a string but you didn't finish it.
3:35 The third error is also a SyntaxError. This happens when you forget the closing parenthesis, like this: print("Hello, world!"
3:50 Python will say "SyntaxError: '(' was never closed." That means you opened a parenthesis but you didn't close it.
4:00 Now, here's how to read an error message. When Python gives you an error, it gives you a lot of information. But the most important part is the last line.
4:10 The last line tells you what kind of error it is and what went wrong. The line above it tells you where the error happened, including the line number.
4:20 So, when you get an error, first read the last line. Then, look at the line number. Then, check your code for typos, capitalization, quotation marks, and parentheses.
4:30 Most errors are simple typos. Don't panic. Just read the error message carefully, and you'll figure it out.
4:40 Now, let's practice. I want you to write a program that prints your name, and then prints three lines about yourself.
4:50 And here's a challenge. Can you create a box of stars around your name? Like this:
5:00 *********
5:05 *  Alice  *
5:10 *********
5:15 You can do this with print statements. Give it a try.
5:25 And that's it for lesson one. In the next lesson, we're going to learn about variables. Variables are like boxes that store information.
5:35 But for now, pat yourself on the back. You've just written your first Python program.
5:45 If you found this lesson helpful, please like, subscribe, and share it with your friends.
5:55 Thank you for watching, and I'll see you in the next lesson.
6:05 Now, let me give you a bit more detail about installing Python and VS Code.
6:15 To install Python, go to python.org, click on Downloads, and download the latest version for your operating system. During installation, make sure to check the box that says "Add Python to PATH." This is very important.
6:30 To install VS Code, go to code.visualstudio.com, download it, and install it. Once installed, you'll need to install the Python extension. You can do this by clicking on the Extensions icon and searching for "Python."
6:45 Once you have both installed, you're ready to write your first program.
6:55 Now, let me explain a bit more about how Python works. When you run a Python program, the Python interpreter reads your code line by line and executes it.
7:05 If it encounters an error, it stops and tells you what went wrong. If there are no errors, it runs to completion.
7:15 And that's the basics of Python. It's a simple language, but it's also very powerful. You can use it to build websites, analyze data, create games, and much more.
7:25 So, welcome to the world of programming. I'm excited to have you here.
7:35 And remember, the best way to learn programming is by doing. So, write code every day, even if it's just for a few minutes.
7:45 Practice makes perfect. And the more you practice, the better you'll get.
7:55 So, let's keep going. In the next lesson, we'll learn about variables.
8:05 Thank you for watching.
8:15 And I'll see you in the next lesson.
8:25 So, I hope you enjoyed this first lesson. If you did, please like and subscribe.
8:35 And let me know in the comments what you thought of this lesson.
8:45 Thank you for watching.
8:55 And I'll see you in the next video. Goodbye.
9:05 And remember, programming is a journey. It takes time to learn, but it's worth it.
9:15 So, keep practicing, and don't give up.
9:25 Thank you for watching.
9:35 And I'll see you in the next lesson.
9:45 Goodbye.
9:55 And one more thing. If you have any questions, please leave them in the comments.
10:05 I'll do my best to answer them.
10:15 Thank you for watching.
10:25 And I'll see you in the next lesson.
10:35 Goodbye.
