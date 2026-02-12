# solved-cs6035-binexp-01-basic-overflow-2-spring-2026
**TO GET THIS SOLUTION VISIT:** [[SOLVED] CS6035 Binexp 01_basic_overflow_2 Spring 2026](https://www.ankitcodinghub.com/product/cs6035-binexp-01_basic_overflow_2-spring-2026-solved/)


---

📩 **If you need this solution or have special requests Email:** ankitcoding@gmail.com 
📱 **WhatsApp:** +1 419 877 7882  
📄 **Get a quote instantly using this form:** [Ask Homework Questions](https://www.ankitcodinghub.com/services/ask-homework-questions/)

*We deliver fast, professional, and affordable academic help.*

---

<h2>Description</h2>



<div class="kk-star-ratings kksr-auto kksr-align-center kksr-valign-top" data-payload="{&quot;align&quot;:&quot;center&quot;,&quot;id&quot;:&quot;145119&quot;,&quot;slug&quot;:&quot;default&quot;,&quot;valign&quot;:&quot;top&quot;,&quot;ignore&quot;:&quot;&quot;,&quot;reference&quot;:&quot;auto&quot;,&quot;class&quot;:&quot;&quot;,&quot;count&quot;:&quot;1&quot;,&quot;legendonly&quot;:&quot;&quot;,&quot;readonly&quot;:&quot;&quot;,&quot;score&quot;:&quot;5&quot;,&quot;starsonly&quot;:&quot;&quot;,&quot;best&quot;:&quot;5&quot;,&quot;gap&quot;:&quot;4&quot;,&quot;greet&quot;:&quot;Rate this product&quot;,&quot;legend&quot;:&quot;5\/5 - (1 vote)&quot;,&quot;size&quot;:&quot;24&quot;,&quot;title&quot;:&quot;CS6035 Binexp 01_basic_overflow_2 Spring 2026&quot;,&quot;width&quot;:&quot;138&quot;,&quot;_legend&quot;:&quot;{score}\/{best} - ({count} {votes})&quot;,&quot;font_factor&quot;:&quot;1.25&quot;}">

<div class="kksr-stars">

<div class="kksr-stars-inactive">
            <div class="kksr-star" data-star="1" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="2" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="3" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="4" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" data-star="5" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
    </div>

<div class="kksr-stars-active" style="width: 138px;">
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
            <div class="kksr-star" style="padding-right: 4px">


<div class="kksr-icon" style="width: 24px; height: 24px;"></div>
        </div>
    </div>
</div>


<div class="kksr-legend" style="font-size: 19.2px;">
            5/5 - (1 vote)    </div>
    </div>
Step C.2: Exercise 1

<strong>O1_basic_overflow_2 [5 pts]</strong>

<strong>Resources</strong>

<ul>
<li><strong>See our</strong><strong> buffer overflow tutorial video</strong></li>
<li><strong>py </strong><strong>(see the Instructor’s Note in the code comments)</strong></li>
</ul>
<strong>Challenge Instructions</strong>

<strong>In this task you will learn details about binaries compiled from C code (with gcc) in a Linux</strong>

<strong>environment, and how some basic things can be exploited such as process redirection or control </strong><strong>flow hijacking. We strongly encourage students consult the intro video included in the resources </strong><strong>section above to help orient you to the task more generally.</strong>

<strong>For this task you have an executable binary named </strong><strong>flag </strong><strong>which is vulnerable to a buffer overflow in </strong><strong>one of its functions. We will be using a Python exploitation library called </strong><strong>pwntools </strong><strong>to automate some of the overflow techniques and get the binary to call a function it otherwise wouldn’t have. This </strong><strong>function called </strong><strong>call_me0 </strong><strong>generates a key using your Gradescope User ID to get a valid flag that you </strong><strong>will ultimately write to your </strong><strong>project_binexp.json </strong><strong>file for grading.</strong>

<strong>Now we will run the binary just to see what the program is doing:</strong>

&nbsp;

2/9/26, 12:08 AM&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Stage C – Stack Smashing — (3 flags) I CS 6035

<strong>$ cd –/project/01_basic_overflow_2 </strong><strong>$ ./flag</strong>

<table>
<tbody>
<tr>
<td width="620"><strong>cs6035Mcs6035:-/project_ctf/60_intro$</strong><strong> cd</strong><strong> ../01_basic_overflow_2/ </strong><strong>cs60350cs6035:-/proiect_ctfp1</strong><strong>_basic_overflow_,_$</strong><strong> ./flag</strong>

<strong>Feed Me A Stray String:</strong>
</td>
</tr>
</tbody>
</table>
<strong>We see the binary is asking for a string. Input any text you want or just press enter and you’ll (likely) </strong><strong>see that the program does nothing and just exits. That would align with our expectations from </strong><strong>reading the source code (flag. ). If we look into the</strong><strong> read()</strong><strong> function, we can learn…</strong>

<strong>read() attempts to read up to </strong><strong><em>count </em></strong><strong>bytes from file descriptor </strong><strong><em>fd </em></strong><strong>into the buffer starting at *buf</strong>

<strong>Oh no! In this case, read() will write up to 1000 bytes into the buffer, but buffer is only sized for a</strong>

<strong>lesser amount. As we learned earlier, a buffer overflow occurs when too much data is fed into an </strong><strong>unprotected (or poorly protected) data buffer; it would appear that </strong><strong>flag </strong><strong>is vulnerable to a buffer </strong><strong>overflow.</strong>

<strong>DEVELOPING THE EXPLOIT</strong>

<strong>Open </strong>e . py <strong>with your preferred text editor (the VM comes with </strong><strong>xed </strong><strong>by default) and analyze the </strong><strong>content and comments. Once you understand what they do, proceed to uncomment the code in </strong><strong>Part 1 and fill out the cyclic() size. What size do you need to make </strong><strong>payload </strong><strong>in order to trigger </strong><strong>the segmentation fault from the buffer overflow?</strong>

<strong>After this, run the exploit through GDB:</strong>

<strong>python3 /home/binexp/project/Ol_basic_overflow_2/e.py dbg</strong>

<strong>This will open up a GDB terminal with a breakpoint set at main(). Within that terminal, pass the </strong><strong>“continue” or “c” command to resume the process execution.</strong>
