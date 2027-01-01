<p align="center">
  <strong>
    بسم الله الرحمن الرحيم
    <br>
    والصلاة والسلام على أشرف الخلق والمرسلين
  </strong>
</p>

After launching the challenge and opening the website, the first thing I did was start using it and testing the available options to understand what it does and how it works. I discovered that it’s an interface simulating a CLI, featuring a game where you make various selections.

Once I understood the concept, I began to wonder : 
<br>
where does it get the answers or the feedback when I select an incorrect option? How does it determine that I’ve made a mistake?
<br>
I hypothesized that the logic governing this might reside in the JavaScript code. 
<br>
So, I opened the `Network tab` and examined the `JavaScript` files, where I discovered three JS files.

![JS Files](Assets/flagCommand/JavaScript.png)


If you take a look at the `main.js` file, you’ll see that as soon as the website loads, it executes a function called `startCommander`, which performs two tasks.

![start commander](Assets/flagCommand/startCommander.png)

It begins displaying the text stored in `INFO`—within the `command.js` file—on the interface.

![info text](Assets/flagCommand/info.png)


And it executes another async function alongside it, called `fetchOptions`.

![fetchOptions function](Assets/flagCommand/fetchOptions.png)

In short, this function performs a GET request to `/api/options`. Once the request is resolved, it extracts the JSON data from the response body and passes it to another `.then()` block, where it retrieves the `allPossibleCommands` object and stores it in a variable named `availableOptions`.
<br>
So, our variable now contains the data of the object we retrieved.

---

And when we return to the next function, called `CheckMessage`...

![check massege fun](Assets/flagCommand/checkMassege.png)

You will find a condition
<br>
looking at the `if statement`, you’ll see that in order to send a request to our `/api/monitor` endpoint, you must satisfy at least one of the following two conditions :
- The command must be one of the commands included in the `availableOptions` variable, which are displayed in the program based on a specific `currentStep`.
- Or the command you entered is included in the `secret` list within the `availableOptions` object.
  
Once this condition is met, it sends a `request`, receives the corresponding `response`, examines the data contained within it, and then applies a condition based on that data.

- If the data we receive contains `game over`, it means the game is lost; in this case, a function called `playerLost`—imported from the `game.js` file—should be executed.
- If the returned data doesn't contain that, it checks whether it contains `HTB`. If it does, then you’ve won the game, and it reveals the flag.

---
 
In this game, to win and retrieve the flag, you must select the correct command at each new step or stage. You need to continue doing this until you reach the very end of the maze—or forest—at which point you will receive a message containing the string `HTB`, securing your win and revealing the flag.

Alright, that’s good so far.
<br>
So, what are the correct choices I should keep picking to reach the end of the game, win, and get the flag?!
<br>
Alright, let’s take a look at the next condition—right there in the same function, you’ll see that there are several conditions defined.

![correct Command](Assets/flagCommand/correctCommands.png)

If it’s not like that, then is it like this?

From this, we can understand that the condition compares the option you have selected with the correct option. If it is correct, it updates the value of the "current step" variable  you are currently in—which confirms that this is indeed the correct choice.

So, why does it update the value of `currentStep`?
<br>
This way, when it returns to the beginning of the function—at the first condition—it knows which step you are currently in, allowing it to check whether a given command exists within that specific step, and so on.

We’ve got the right choices now; I went ahead and selected them, and they all turned out to be correct.
<br>
But when I finally reached `Step 4`, I found that there were still some options that weren't mentioned in the condition.
<br>
I thought that perhaps for the final stage, there wouldn't be a need to update `currentStep`.
<br>
So, I tried choosing different options each time, but they all ended up returning the `same result`
a message that concludes with the words `GAME OVER` which causes us to lose.

Doesn't this mean we’ll just keep losing?

![losing](Assets/flagCommand/noob.jpeg)

---

Do you remember the second condition within the `if Condition`—the one said that...

- Your command should be included in the `secret` list found within our variable named `avaliableOptions`.
<br>

I said that this is the Command that returns the word `HTB` and returns the flag and we win because all the other Commands that follow `currentStep` all end in loss.

So, I went back to look at the `/api/options` request—the one sent right at the start, as soon as the application launches—from which we retrieve the object that gets stored in the `availableOptions` variable.
<br>
I opened `Burp Suite` and found its request and response in the `HTTP history`.
<br>

![request /api/options](Assets/flagCommand/request_options.jpg)

As I expected, the response contained the standard commands—which rely on the `currentStep`—as well as the `secret command`.

I took the secret command, entered it into the website.

Since the format of flag is `HTB{flag}`

![flag](Assets/flagCommand/flag.png)

The final result is : `HTB{D3v3l0p3r_t00l5_4r3_b35t__t0015_wh4t_d0_y0u_Th1nk??}`

---

![done](Assets/flagCommand/done.jpg)

Thanks for your time ;)
