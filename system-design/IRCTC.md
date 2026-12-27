Why IRCTC at 10 AM is a tougher system design problem than standard e-commerce flash sales.  

When engineers look at platforms like Flipkart during Big Billion Days, they often assume scaling is simply about adding more servers. 
However, the nature of the traffic differs fundamentally:  

Planned Scale: Flipkart anticipates its peak months in advance, allowing for extensive caching, read-heavy optimizations, and distributed load balancing.  

High-Contention Writes (Tatkal): Millions of users compete for the exact same finite resource (seat inventory) at the exact same second. This creates a severe write-lock and database contention bottleneck rather than a standard throughput problem.  

To master real-world systems architecture beyond standard textbook examples, we must study how engineering teams handle extreme scale under pressure.  

Here is a curated list of 10 essential engineering talks covering India's largest platforms:  
1. Scaling Hotstar for 25 million concurrent viewers - Gaurav Kamboj (46 min)
Link: youtu.be/QjvyiyH4rr0
2. How JioCinema streams IPL to 20 million devices - Prachi Sharma and Arpit Bhayani (45 min)
Link: youtu.be/36N1Bz7qW0A
3. Live streaming at world-record scale - Ashutosh Agrawal, ex-Chief Architect of JioCinema (1 hr)
Link: youtu.be/qXJ3S3T3xJY
4. How Flipkart built hybrid cloud for scale - Sudhir Reddy (32 min)
Link: youtu.be/juKG07jL8fY
5. Why PhonePe still bets on data centres - Heads of Engineering, PhonePe (53 min)
Link: youtu.be/F7SHH47sWAY
6. If UPI is free, who pays for it? - Nikhil Kamath with PhonePe, Razorpay, and NPCI (4 hrs)
Link: youtu.be/hBvlnWQWpZ0
7. Razorpay's journey to microservices - Arjun Tomer and Arpit Bhayani (50 min)
Link: youtu.be/yqkyq8TPWbg
8. 7+ million Postgres tables - Kailash Nadh, CTO of Zerodha (20 min)
Link: youtu.be/xhi5Q_wL9i0
9. Scaling Kafka at Blinkit and Zomoto - Pradeep Khileri (41 min)
Link: youtu.be/kjGP_kBQdVc
10. IRCTC System Design - Gaurav Sen interviewed by Keerti Purswani (59 min)
Link: youtu.be/j3etJx7M0Sc
