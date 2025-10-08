# Assignment-5-1
Data analysis for the data which was collected via a survey on Amazon Mechanical Turk. Use Python to create statistical summaries demonstrating differences in those who accepted and rejected the coupon.

Jupyter notebook: [assignment5_1_PanktiModi.ipynb](https://github.com/panmodi/assignment-5-1/blob/7b99af89573a75880fc6fc429c8b0a1375027afe/assignment5_1_PanktiModi.ipynb)

Data used: [coupons.csv](https://github.com/panmodi/assignment-5-1/blob/7b99af89573a75880fc6fc429c8b0a1375027afe/data/coupons.csv)

#### Data Processing
* Bar, CoffeeHouse, CarryAway, RestaurantLessThan20, Restaurant20To50 has null values. Replaced those with null
* All ‘less1’ converted to ‘never’
* 'car' column has most of the entires null. e.g. 12576
* Column can be dropped but as in my not using this column to process the data, I have made no change

#### 4. What proportion of the total observations chose to accept the coupon?

* Coupon has acceptance rate of ~57%

#### 2. What proportion of bar coupons were accepted?
```
Output: 
41.00148735746158
6.5200252286345
```
Findings:
* 41% coupons were accepted who got the ‘Bar’ coupon
* That is overall acceptance ~6.5%

#### 3. Compare the acceptance rate between those who went to a bar 3 or fewer times a month to those who went more.
```
Output:
Acceptance rate for any coupon for driver who went to bar 3 or fewer times: 0.5615951683097966
Acceptance rate for any coupon for driver who went to bar 4 or more times: 0.6224561403508772
Acceptance rate for driver with Bar coupon who went to bar 3 or fewer times: 0.37073707370737075
Acceptance rate for driver with Bar coupon who went to bar 3 or more times: 0.7688442211055276
```
Findings:
* We can see from the output numbers that acceptance rate is higher overall when driver goes to bar 4 or more times. But especially if they get a coupon with bar then acceptance rate is ~76%

#### 4. Compare the acceptance rate between drivers who go to a bar more than once a month and are over the age of 25 to the all others.  Is there a difference?
```
Output:
Number of drivers with Bar coupon and who go to a bar more than once a month and are over the age of 25: 420
Acceptance rate: 0.6952380952380952
Number of other drivers: 1597
Acceptance rate: 0.33500313087038197
Number of drivers who go to a bar more than once a month and are over the age of 25: 0.6215340295282679
```
Findings:
* From data you can see that driver who go to bar more and age more than 25 are more likely to use bar coupon

#### 5. Use the same process to compare the acceptance rate between drivers who go to bars more than once a month and had passengers that were not a kid and had occupations other than farming, fishing, or forestry.
```
Output:
Drivers with bar coupon,go to bars more than once a month without kids as passengers had occupations other than fff: 551
Acceptance rate: 0.7132486388384754
Number of other drivers: 1466
Acceptance rate: 0.296043656207367
```
Findings:
* Acceptance rate for above criteria is higher

#### 6. Compare the acceptance rates between those drivers who:
- go to bars more than once a month, had passengers that were not a kid, and were not widowed *OR*
- go to bars more than once a month and are under the age of 30 *OR*
- go to cheap restaurants more than 4 times a month and income is less than 50K.
```
Output:
Drivers with bar coupon who go to bars more than once a month, had passengers that were not a kid, and were not widowed: 551
Acceptance rate: 0.7132486388384754
Drivers with bar coupon who go to bars more than once a month and are under the age of 30: 345
Acceptance rate: 0.7217391304347827
Drivers with bar coupon who go to cheap restaurants more than 4 times a month and income is less than 50K: 344
Acceptance rate: 0.45348837209302323
```
Findings:
* Acceptance is higher when drivers goes to bar more than once a month and passangers are not kids. Also income of the family also matter

# Independent Investigation

### 1. Expiration based analysis. Which one is more likely to be used. Does longer expiration(1d) helps? 
* Direction doesn't have a major impact with accptance of coupon. 
* For '2h' expiration direction_opp to direction_same changed from 0.4912891986062718 to 0.5116459627329193
* For '1d' expiration direction_opp to direction_same changed from 0.6205128205128205 to 0.6455431754874652
* From all above analysis, longer expiration(1d) has more chnages of being used.

### 2. Targeted coupon. If 'CoffeeHouse' is more than 1 and coupon = 'Coffee House' what is the acceptance rate? Does the time matters?
Check the output in the notebook
You can see from above data that if driver goes to 'CoffeeHouse' atleast once and get 'CoffeeHouse' coupon, at 
* 10AM ~0.81 acceptance. 
* 7AM and 6PM ~0.58 acceptance rate
* 2PM ~0.73 acceptance
* 10PM is ~0.5 which is the least acceptance

Further distribution with 'time' with 'expiration' is also added in the notebook
* Time of the day has definitely has impact with acceptance for 'CoffeeHouse' coupon. Similar analysis can be done with other types of coupons too
 
