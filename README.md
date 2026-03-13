<u> Learning Javascript from Digital Clock.</u>

1) Date() Object + setInterval() <br/>
(JavaScript can access the current system time.)

Eg: <br/>
const now = new Date();

To update something every second, we use: <br/>

2) setInterval(function(){
   // code runs every second
},1000) <br/>

(1000 ms = 1 second.)

<u>Important terms</u>

1) new Date() -> Get Current Time <br/>
2) now.getHours() -> Exact hours. <br/>
(same for minutes and seconds)

3) setInterval(updateClock,1000)<br/>
(This updates the clock every second).

What is setInterval()? <br/>
->setInterval() runs a function repeatedly after a fixed time interval. <br/>
Eg: setInterval(myFunction,1000)

What does new Date() do?<br/>
->It creates a Date object representing the current system date and time.