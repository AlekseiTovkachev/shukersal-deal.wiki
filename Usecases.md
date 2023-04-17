# Use-Cases

### I.1 Market initialization

1.  ***<u>Actors:</u>** User.*

2.  ***<u>Post-conditions:</u>***

    1.  *A market that compiles all integrity rules was initiated.*

3.  ***<u>Actions</u>**:*

    1.  *The user enters the market.*

    2.  *The user is identified as a guest.*

### I.2. a. Modifying an external service connection

1.  ***<u>Actor</u>**: Admin*

2.  ***<u>Post-conditions:</u>***

    1.  *The connection with the external service is updated.*

3.  ***<u>Actions:</u>***

    1.  *The admin wants to modify the connection with an external
        service.*

    2.  *The admin enters the external service’s id.*

    3.  *The admin selects the field he wants to modify (name, contact
        number)*

    4.  *The admin enters the new name/contact number.*

    5.  *A message confirming the modifications is displayed to the
        admin.*

4.  ***<u>Alternatives:</u>***

    1.  *A connection to an external service with the entered id doesn’t
        exist.*

        1.  *An informative message is displayed.*

        2.  *The modification is aborted.*

    2.  *An external service with the new name already exists in the
        system.*

        1.  *An informative message is displayed.*

        2.  *The modification is aborted.*

    3.  *The modified property is invalid.*

        1.  *An informative message is displayed.*

        2.  *The modification is aborted.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The connection to the external service exists, the admin enters
a new name that is valid and available.</em></td>
<td><ul>
<li><p><em>The connection is updated.</em></p></li>
<li><p><em>A confirmation message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The connection to the external service does not exist.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The modification is aborted.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>The connection to the external service exists, the new contact
number is too short.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The modification is aborted.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The connection to the external service exists, the admin enters
a new name that is valid but is taken by another external
service.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The modification is aborted.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### I.2. b. Adding an external service connection

1.  ***<u>Actor:</u>** Admin*

2.  ***<u>Post-conditions:</u>***

    1.  *The connection with the external service is added.*

3.  ***<u>Actions:</u>***

    1.  *The admin wants to add a connection with an external service.*

    2.  *The admin selects between payment and delivery service.*

    3.  *The admin enters the name and contact number.*

    4.  *A message confirming the addition is displayed to the admin.*

4.  ***<u>Alternatives:</u>***

    1.  *An external service with the entered name already exists in the
        system.*

        1.  *An informative message is displayed.*

        2.  *The modification is aborted.*

    2.  *The name/contact number is invalid.*

        1.  *An informative message is displayed.*

        2.  *The modification is aborted.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The admin selects to add a connection to an external delivery
service, the name and contact number are valid, the name is
available.</em></td>
<td><ul>
<li><p><em>The connection is added.</em></p></li>
<li><p><em>A confirmation message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The admin selects to add a connection to an external delivery
service, the name is blank.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The addition is aborted.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>The admin selects to add a connection to an external delivery
service, the name and contact number are valid, but another connection
with the same name already exists.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The modification is aborted.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### I.2. c. Removing an external service connection

1.  *<u>**Actor**:</u> Admin*

2.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The connection with the external service is removed.*

<!-- -->

3.  ***<u>Actions:</u>***

<!-- -->

1.  *The admin wants to remove a connection with an external service.*

2.  *The admin enters the external service’s id.*

3.  *A message confirming the addition is displayed to the admin.*

<!-- -->

4.  ***<u>Alternatives:</u>***

<!-- -->

1.  *An external service with the entered id doesn’t exist in the
    system.*

<!-- -->

1.  *An informative message is displayed.*

2.  *The modification is aborted.*

<!-- -->

2.  *The connection is to the only delivery/payment service available in
    the system.*

<!-- -->

1.  *An informative message is displayed.*

2.  *The modification is aborted.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The id of the delivery service exists, and it is not the only
delivery service available in the system.</em></td>
<td><ul>
<li><p><em>The connection is removed.</em></p></li>
<li><p><em>A confirmation message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The id of the delivery service doesn’t exist in the
system.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The addition is aborted.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>The id of the delivery service exists but it is the only
delivery service available in the system.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The modification is aborted.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### I.3 Process payment via external service

1.  ***<u>Actors:</u>** External payment system.*

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *A shipping is confirmed.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The payment was made.*

<!-- -->

4.  ***<u>Parameters</u>**: Transaction details (amount, credit card
    number, expiration date, cvc, full name and Id of the card’s
    holder), payment service id.*

5.  ***<u>Actions</u>**:*

<!-- -->

1.  *The System approaches the external payment service.*

<!-- -->

1.  *The referral includes the transaction details.*

<!-- -->

2.  *The External payment service returns confirmation that the payment
    was successful.*

<!-- -->

6.  ***<u>Alternatives</u>**:*

<!-- -->

1.  *The billing failed.*

<!-- -->

1.  *The billing is aborted.*

2.  *The external system rejects the payment.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The billing succeeded.</em></td>
<td><ul>
<li><p><em>The payment was made.</em></p></li>
<li><p><em>The external payment service returns a confirmation that the
payment was successful.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The billing failed.</em></td>
<td><ul>
<li><p><em>The payment was aborted.</em></p></li>
<li><p><em>The external system rejects the payment.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### I.4 Process delivery via external service

1.  *<u>**Actors**:</u> External delivery system**.***

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *The user has at least one item in his cart.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The delivery was confirmed.*

<!-- -->

4.  ***<u>Parameters</u>**: Delivery details (receiver’s full name,
    phone number, address, and postal code), items to be delivered,
    delivery service id.*

5.  ***<u>Actions</u>**:*

<!-- -->

1.  *The System approaches the external delivery service.*

<!-- -->

1.  *The referral includes the delivery details.*

<!-- -->

2.  *The External delivery service returns a confirmation that the
    delivery is possible.*

<!-- -->

6.  ***<u>Alternatives</u>**:*

<!-- -->

1.  *The delivery is not possible.*

<!-- -->

1.  *The external system declines the delivery.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The delivery was approved.</em></td>
<td><ul>
<li><p><em>The external delivery service returns a confirmation that the
delivery is possible.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The delivery was not possible.</em></td>
<td><ul>
<li><p><em>The external system rejects the delivery.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### I.5/I.6 Receiving a notification.

1.  ***<u>Actor:</u>** Member*

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *An event that concerns the member occurred.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The member received the notification.*

<!-- -->

4.  ***<u>Actions</u>**:*

<!-- -->

1.  *The member was visiting the market at the time the event occurred.*

<!-- -->

1.  *The member is alerted by the real time notification and can read
    its content.*

<!-- -->

5.  ***<u>Alternatives:</u>***

<!-- -->

1.  *The member was not visiting the market at the time the event
    occurred.*

<!-- -->

1.  *The member will receive the halted notification the next time he
    logs in to the market.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><p><em>The member is the owner of a shop from which a customer
purchased an item.</em></p>
<p><em>The member is logged in at the time of the
purchase.</em></p></td>
<td><ul>
<li><p><em>The member gets a real time notification which notifies him
of the purchase</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><p><em>The member is the owner of a shop from which a customer
purchased an item.</em></p>
<p><em>The member is not logged in at the time of the
purchase.</em></p></td>
<td><ul>
<li><p><em>The member gets a halted notification which will notify him
of the purchase the next time he logs in to the market.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.1.1 Enter as a guest

1.  ***<u>Actor:</u>** Unsigned user*

2.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *A new guest instance will be created.*

<!-- -->

3.  ***<u>Actions</u>**:*

<!-- -->

1.  *Create a new guest object that is related to the client’s IP.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The user is unsigned when the user tries to enter as a
guest</em></td>
<td><ul>
<li><p><em>A new guest object is created</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The user is logged in as a guest or a member when the user tries
to enter as a guest</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### 

### II.1.2 Logout

1.  ***<u>Actor:</u>** Member*

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *The member is logged in.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The member is logged out.*

<!-- -->

4.  ***<u>Actions</u>**:*

<!-- -->

1.  *Remove the client information from the member object.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The member is logged in.</em></td>
<td><ul>
<li><p><em>The member is logged out</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The member is not logged in.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.1.3 Sign-Up

1.  ***<u>Actor:</u>** Guest*

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *The user is a guest (not a member).*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *A new member instance is created with the guest’s cart and
    > purchases.*

<!-- -->

4.  ***<u>Parameters:</u>** Username, password.*

5.  ***<u>Actions</u>**:*

<!-- -->

1.  *Check if the username is available.*

2.  *Create a new member instance with the shopping cart and purchases
    > the guest had with the username and password inserted.*

3.  *Remove the guest instance from the market.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *Found the same username in the market as inserted.*

<!-- -->

1.  *Display an error message.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The member is a guest</em></td>
<td><ul>
<li><p><em>A new member is created.</em></p></li>
<li><p><em>The guest instance is removed from the market.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The member is logged in</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>The username already used</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.1.4 Login

1.  ***<u>Actor:</u>** Guest*

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *The user is a guest (not a member)*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The guest is logged in.*

<!-- -->

4.  ***<u>Parameters:</u>** Username, password.*

5.  ***<u>Actions</u>**:*

<!-- -->

1.  *Check for a member with the same username and password as given.*

2.  *Attach the found member to the client.*

3.  *Send back the related information of the member to the client.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *Failed to find a member with the given username and password.*

<!-- -->

1.  *Display an error message.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The user is a guest and there is a member with the same username
and password</em></td>
<td><ul>
<li><p><em>A new member is created.</em></p></li>
<li><p><em>The guest instance is removed from the market.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The member is logged in</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>The username and the password are not matching</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.2.1 Getting shops and products information

1.  ***<u>Actor:</u>** User*

2.  ***<u>Actions</u>**:*

<!-- -->

1.  *Get all the stores and their products.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The user viewed the shop list</em></td>
<td><ul>
<li><p><em>List of all shops and their products is shown.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### 

### II.2.2 Searching products

1.  ***<u>Actor:</u>** User*

2.  ***<u>Parameters:</u>** Search string, list of constraints*

3.  ***<u>Actions</u>**:*

<!-- -->

1.  *Get all products from every store.*

2.  *For each constraint, remove the irrelevant product.*

3.  *Search for products that the search string is their category/ their
    name/ part of their name.*

4.  *Return the result to the user.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The user searched a product that has the same name as
inserted</em></td>
<td><ul>
<li><p><em>The product is shown up</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Positive</strong></em></td>
<td><em>The user searched a product that its name contains the search
string</em></td>
<td><ul>
<li><p><em>The product is shown up</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The user searched a product that has the same category as
inserted</em></td>
<td><ul>
<li><p><em>The product is shown up</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The user searched a product that doesn't exists</em></td>
<td><ul>
<li><p><em>“No product found” message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>The user searched a product that is rejected by the
filters</em></td>
<td><ul>
<li><p><em>“No product found” message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.2.3 Adding a new item to the basket

1.  ***<u>Actors:</u>** User*

2.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *An item with a given ID is added to the shop’s basket that belongs
    to the User.*

<!-- -->

3.  ***<u>Parameters:</u>** Item ID number, shop ID number*

4.  ***<u>Actions:</u>***

<!-- -->

1.  *User: Choose an item from the shop list*

2.  *System: Add the item’s ID into the corresponding shop basket.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 24%" />
<col style="width: 34%" />
<col style="width: 40%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Try to add an item from an existing shop into the shop basket of
the actor.</em></td>
<td><ul>
<li><p><em>The item is added to the shop’s basket that belongs to the
user.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>Try to add an item from an existing shop into the shop basket of
another (not the actor) user.</em></td>
<td><ul>
<li><p><em>The item is not added to the basket.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.2.4 Removing an item from the basket

1.  ***<u>Actors:</u>** User*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *User has at least one non-empty shop basket.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *An item with a given ID is removed from the shop’s basket that
    belongs to the User.*

<!-- -->

4.  ***<u>Parameters:</u>** Item ID number, shop ID number*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *User: Choose an item from the shop basket.*

2.  *System: Remove the item from the corresponding shop basket.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *The item is not in the basket.*

<!-- -->

1.  *Display an error message.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Try to remove an item from the actor’s basket</em></td>
<td><ul>
<li><p><em>The item is removed</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>Try to remove an item not from the actor’s basket</em></td>
<td><ul>
<li><p><em>An error message is displayed.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>Try to remove an item not from the actor’s basket</em></td>
<td><ul>
<li><p><em>An error message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### 

### II.2.5 Purchase a shopping cart

1.  ***<u>Actor:</u>** User*

2.  ***<u>Pre-Conditions</u>**:*

<!-- -->

1.  *The user has at least one item in his shopping cart*

<!-- -->

3.  ***<u>Post-Conditions:</u>***

<!-- -->

1.  *The user’s shopping cart is empty.*

2.  *The shops’ inventory is updated.*

3.  *The purchase is documented in the user’s and in the shop’s purchase
    history.*

<!-- -->

4.  ***<u>Parameters:</u>** Shopping cart, user id*

5.  ***<u>Actions</u>**:*

<!-- -->

1.  *The user wants to purchase the items in his shopping cart.*

2.  *For each shopping basket in the shopping cart:*

<!-- -->

1.  *The system verifies that the purchase policy of the store is
    adhered to.*

2.  *The system verifies that the quantity of each item in the basket
    doesn’t exceed the amount in stock.*

3.  *[(See Check availability in stock)](\l)The system displays both
    full and final prices of the items in the shopping basket according
    to the store’s discount policy.*

<!-- -->

3.  *The system displays the total price of the purchase.*

4.  *The user chooses an available delivery service.*

5.  *The user enters the receiver’s full name, phone number, address,
    and postal code.*

6.  *The shipping is confirmed by the delivery service.*

7.  *The user chooses a payment service.*

8.  *The user enters payment details: credit card number, expiration
    date, cvc, full name and Id of the card’s holder.*

9.  *The system approaches an external payment service.*

10. *The payment is confirmed by the payment service.*

11. *For each shopping basket in the shopping cart:*

<!-- -->

1.  *The appropriate store’s inventory is updated.*

2.  *The system notifies the appropriate shop’s owners that items were
    purchased from their shop.*

<!-- -->

12. *The system displays a purchase confirmation message to the user.*

13. *The seller receives his payment.*

14. *The shopping cart is emptied.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *At least one of the shopping baskets doesn’t follow the purchase
    policy of the appropriate store.*

<!-- -->

1.  *An informative message is displayed to the user.*

2.  *The purchase is canceled.*

<!-- -->

2.  *At least one of the items in the cart is out of stock.*

<!-- -->

1.  *An informative message is displayed to the user.*

2.  *The purchase is canceled.*

<!-- -->

3.  *At least one of the details the user entered in step 5/8 is
    invalid.*

<!-- -->

1.  *An informative message is displayed to the user.*

2.  *The user re-enters the details.*

3.  *Continue to step 6/9 respectively.*

<!-- -->

4.  *The shipping is not confirmed by the external delivery service.*

<!-- -->

1.  *An informative message is displayed to the user.*

2.  *Back to step 4.*

<!-- -->

5.  *The payment is rejected by the external payment service.*

<!-- -->

1.  *An informative message is displayed to the user.*

2.  *Back to step 7.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>All the baskets in the shopping cart adhered to the appropriate
shop’s purchase policy, all the items are in stock, the shipping and
payment are confirmed.</em></td>
<td><ul>
<li><p><em>The purchase is confirmed and documented.</em></p></li>
<li><p><em>The shop owners are notified about the
purchase.</em></p></li>
<li><p><em>The shops’ inventory is updated.</em></p></li>
<li><p><em>The user’s shopping cart is empty.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>One of the baskets in the cart doesn’t follow the purchase
policy of the appropriate store, all the items are in stock.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The purchase is canceled.</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>All the baskets in the shopping cart adhered to the appropriate
shop’s purchase policy, one of the items in the cart is out of
stock.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The purchase is canceled.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

#### 

#### 

#### 

#### <span dir="rtl"> </span>Check availability in stock

1.  ***<u>Actors:</u>** Store owner*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store owner has inventory management permissions over the
    specified store.*

<!-- -->

3.  ***<u>Parameters:</u>** Store id, a list of products and the desired
    quantities.*

4.  ***<u>Actions:</u>***

<!-- -->

1.  *For each product:*

<!-- -->

1.  *The system checks if the quantity in stock is equal to or greater
    than the desired quantity.*

<!-- -->

2.  *The system confirms that all the listed products are available.*

<!-- -->

5.  ***<u>Alternatives:</u>***

<!-- -->

1.  *At least one of the items in the cart is out of stock.*

<!-- -->

1.  *An informative message is displayed to the store owner.  
    *

### II.3.1 Log-out

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Post conditions</u>**: The member is not logged in.*

3.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: Logs out of the system*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Member logs out</em></td>
<td><ul>
<li><p><em>The member is not logged in.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>A user that did not log in logs out</em></td>
<td><ul>
<li><p><em>The log-out fails.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.2 Opening a store

1.  ***<u>Actors:</u>** Member, System*

2.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The new store is opened with the member as its founder.*

<!-- -->

3.  ***<u>Parameters:</u>** Unique (unused) store name*

4.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: Opens a store.*

2.  *The system grants the user the shop founder permissions for the
    store he opened.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Member opens a store</em></td>
<td><ul>
<li><p><em>The system grants the user the shop founder permissions for
the store he opened.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The member opens a store with the name that is already
used</em></td>
<td><ul>
<li><p><em>The store opening fails.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.3/II.3.4 Writing reviews about purchased products or rating the products

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The member has bought at least one item.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The item receives a review written by the user.*

<!-- -->

4.  ***<u>Parameters:</u>** item ID number, shop ID number*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: Chooses an item from bought items*

2.  *Member: Writes a review for this item and sends it or rates it*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *Member rates one of the items he bought.*

2.  *Member writes a review for an item he didn’t receive.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Member writes a review for one of the items he bought</em></td>
<td><ul>
<li><p><em>The reviewing is successful.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>Member sends an empty review</em></td>
<td><ul>
<li><p><em>The reviewing fails.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.5 Sending messages to the store

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Post conditions:</u>***

<!-- -->

1.  *The shop management staff can access the message sent by the
    Member.*

<!-- -->

3.  ***<u>Parameters:</u>** Shop ID number*

4.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: Chooses a shop*

2.  *Member: Sends a message to the shop*

<!-- -->

5.  ***<u>Alternatives:</u>***

<!-- -->

1.  *User writes a message to a closed store.*

<!-- -->

1.  *An informative error message Is displayed.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>User sends a message to a store</em></td>
<td><ul>
<li><p><em>The message is received by the store's owners.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>User sends an empty message</em></td>
<td><ul>
<li><p><em>An informative error message Is displayed</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.6 Submitting complaints

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The member made at least one order.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The administrator receives a complaint from the member.*

<!-- -->

4.  ***<u>Parameters:</u>** order ID number, complain text*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: Submits a complaint regarding an order the member made.*

2.  *System: Sends the complaint to the administrator.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 35%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Member sends a complaint regarding an order he made</em></td>
<td><ul>
<li><p><em>The administrator receives a complaint from the
member.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>Member sends a complaint regarding an order he didn't make
(illegal order ID)</em></td>
<td><ul>
<li><p><em>An informative error message Is displayed</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.7/II.6.4 Browse personal purchase history.

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Parameters:</u>** Member’s id*

3.  ***<u>Actions:</u>***

<!-- -->

1.  *The member wants to browse his purchase history.*

2.  *The system displays the member’s purchase history.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 24%" />
<col style="width: 36%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The member has previous purchases.</em></td>
<td><ul>
<li><p><em>A list of the member’s previous purchases is
displayed.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The member doesn’t have previous purchases.</em></td>
<td><ul>
<li><p><em>An empty list is presented to the member.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.8 Accessing the account details and changing them

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *Member’s account details are changed (optional)*

<!-- -->

3.  ***<u>Parameters:</u>** new account details(optional)*

4.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: checks his account details*

<!-- -->

5.  ***<u>Alternatives:</u>***

<!-- -->

1.  *Member: makes changes to the account details*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 24%" />
<col style="width: 36%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Member checks his account details.</em></td>
<td><ul>
<li><p><em>The member’s account details are displayed.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Positive</strong></em></td>
<td><em>Member updates his account details</em></td>
<td><ul>
<li><p><em>Member’s account details are changed</em></p></li>
</ul></td>
</tr>
<tr class="even">
<td><em><strong>Negative</strong></em></td>
<td><em>Member updates his account details with illegal data.</em></td>
<td><ul>
<li><p><em>An informative error message Is displayed</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.3.9 Upgrading security level

1.  ***<u>Actors:</u>** Member*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The member’s account’s security level is not maximal.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The security level of the member's account is upgraded.*

<!-- -->

4.  ***<u>Parameters:</u>** Security questions and answers to them*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *Member: Upgrades his account security level and provides security
    questions and answers*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 24%" />
<col style="width: 36%" />
<col style="width: 39%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Member upgrades the account security level</em></td>
<td><ul>
<li><p><em>The security level of the member's account is
upgraded.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Positive</strong></em></td>
<td><em>Member asks to upgrade the account security level but does not
provide the security questions</em></td>
<td><ul>
<li><p><em>An informative error message Is displayed</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.1 Managing the store's inventory

1.  ***<u>Actors:</u>** Store owner*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store owner has inventory management permissions over the
    specified store.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The store's inventory is up to date.*

<!-- -->

4.  ***<u>Parameters:</u>** Store id*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *If the store owner wants to add a new product:*

    1.  *The store owner enters the new product's name, serial number,
        description, price, and quantity.*

    2.  *The system adds the new product to the list of available
        products of the store.*

    3.  *A message confirming the addition is displayed.*

2.  *If the store owner wants to modify a product's details.*

> *The store owner enters the product's serial number.*

1.  *The store owner enters a new name/description/price.*

2.  *The product's details are updated.*

3.  *A message confirming the modification is displayed.*

<!-- -->

3.  *If the store owner wants to remove a product.*

    1.  *The store owner enters the product's serial number.*

    2.  *The product is removed.*

    3.  *A message confirming the removal is displayed.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *If one of the following occurs:*

    1.  *The store owner enters a blank name/ description.*

    2.  *The store owner enters a serial number that belongs to another
        product.*

    3.  *The store owner enters a price which is equal to 0 or
        negative.*

    4.  *The store owner enters a negative quantity.*

    5.  *A product with the entered serial number doesn’t exist.*

        1.  *An informative message is displayed.*

        2.  *The operation is aborted.*

***<u>Acceptance test:</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The store owner wants to add a new product, he enters valid
name, serial number, description, price, and quantity.</em></td>
<td><ul>
<li><p><em>The new product is added to the store's
inventory.</em></p></li>
<li><p><em>A message that confirms the addition is
displayed.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The store owner wants to add a new product, he enters valid
name, serial number, description and price he enters a negative number
as quantity.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
<li><p><em>The operation is aborted.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.4 Store owner promotes another member to be a new store owner

1.  ***<u>Actors:</u>** Store owner, Member*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store owner is logged in and the member is registered.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The member becomes a new shop owner under the original shop owner.*

<!-- -->

4.  ***<u>Parameters:</u>** Member id*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *The owner promotes another member to be a new shop owner.*

2.  *The member confirms his promotion.*

***<u>Acceptance test:</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>Store owner promotes a registered member to be a new store owner
at his store</em></td>
<td><ul>
<li><p><em>The member becomes a new shop owner under the original shop
owner</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>Store owner tries to promote an unregistered member to be a new
store owner at his store.</em></td>
<td><ul>
<li><p><em>An informative message is displayed.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.6 Store owner promotes another member to be a new store manager

1.  ***<u>Actors:</u>** Store owner, Member*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store owner is logged in and the member is registered.*

<!-- -->

3.  ***<u>Post-conditions:</u>***

<!-- -->

1.  *The member becomes a new shop manager under the original shop
    owner.*

<!-- -->

4.  ***<u>Parameters:</u>** Member id.*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *The owner promotes another member to be a new store manager.*

2.  *The member confirms his promotion.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *The shop owner is notified that the member is not registered.*

***<u>Acceptance test:</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The store owner promotes a registered member to be a new store
manager at his store.</em></td>
<td><ul>
<li><p><em>The member becomes a new shop manager under the original shop
owner.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The store owner tries to promote an unregistered member to be a
new store manager at his store</em></td>
<td><ul>
<li><p><em>The shop owner is notified that the member is not
registered.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.7 Store owner changes the permissions of a store manager

1.  ***<u>Actors:</u>** <span dir="rtl"></span>Store owner, Store
    manager*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store owner logged in.*

2.  *The manager was promoted by the store owner or by someone that was
    promoted by the store owner.*

<!-- -->

3.  ***<u>Post conditions:</u>***

<!-- -->

1.  *The manager's permissions are changed according to owner changes.*

<!-- -->

4.  ***<u>Parameters:</u>** Manager id.*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *The owner changes the permissions of a manager who is under him.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *The shop owner is notified that he cannot change the manager's
    permissions.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The store owner changes the permissions of a store manager who
is under his responsibility.</em></td>
<td><ul>
<li><p><em>The manager's permissions are changed according to owner
changes.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The store owner tries to change the permissions of a store
manager who is not under his responsibility.</em></td>
<td><ul>
<li><p><em>The shop owner is notified that he cannot change the
manager's permissions.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.9 Store founder closes his store

1.  ***<u>Actors:</u>** Store founder*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store founder is the member who opened the store in the
    system.*

<!-- -->

3.  ***<u>Post conditions:</u>***

<!-- -->

1.  *The shop is closed, and members of the system cannot view it.*

<!-- -->

4.  ***<u>Parameters:</u>** Store id.*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *The founder closes the shop.*

2.  *All the shop owners and managers are notified.*

<!-- -->

6.  ***<u>Alternatives:</u>***

<!-- -->

1.  *The shop owner is notified that he cannot close the shop.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The store founder closes his shop.</em></td>
<td><ul>
<li><p><em>The shop is closed, and members of the system cannot view
it.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The store owner (who is not the founder) tries to close the
shop.</em></td>
<td><ul>
<li><p><em>The shop owner is notified that he cannot close the
shop.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.11 Store owner requests information about the store

1.  ***<u>Actors:</u>** <span dir="rtl"></span>Store owner*

2.  ***<u>Pre-conditions:</u>***

<!-- -->

1.  *The store owner is logged in.*

<!-- -->

3.  ***<u>Post conditions:</u>***

<!-- -->

1.  *The store owner gets all the information that he asked for.*

<!-- -->

4.  ***<u>Parameters:</u>** Store id.*

5.  ***<u>Actions:</u>***

<!-- -->

1.  *The store owner views all the workers (store owners and managers)
    in the store.*

2.  *The store owner views the permissions that store managers have.*

<!-- -->

6.  ***<u>Alternative:</u>***

<!-- -->

1.  *The member is notified that he cannot view the information.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The store owner requests to view the information.</em></td>
<td><ul>
<li><p><em>The store owner gets all the information that he asked
for.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>Regular members request to view the information.</em></td>
<td><ul>
<li><p><em>The member is notified that he cannot view the
information.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>

### II.4.13/ II.6.4 Browse shop’s purchase history.

1.  ***<u>Actors:</u>** Seller/Admin*

2.  ***<u>Pre-conditions</u>**:*

<!-- -->

1.  *The seller has browsing permissions over the shop’s purchase
    history.*

2.  *A shop with the given id exists.*

<!-- -->

3.  ***<u>Parameters:</u>** Shop id*

4.  *<u>**Actions**:</u>*

<!-- -->

1.  *The admin/seller wants to browse the purchase history of the shop.*

2.  *The system presents the shop’s purchase history to the
    seller/admin.*

<!-- -->

5.  ***<u>Alternatives:</u>***

<!-- -->

1.  *The shop doesn’t have previous purchases.*

    1.  *An empty list is presented to the seller/admin.*

***<u>Acceptance Tests</u>***

<table>
<colgroup>
<col style="width: 25%" />
<col style="width: 41%" />
<col style="width: 33%" />
</colgroup>
<tbody>
<tr class="odd">
<td><em><strong>Positive/Negative</strong></em></td>
<td><em><strong>Scenario</strong></em></td>
<td><em><strong>Outcome</strong></em></td>
</tr>
<tr class="even">
<td><em><strong>Positive</strong></em></td>
<td><em>The seller has browsing permissions over the shop’s purchase
history which contains at least one purchase record.</em></td>
<td><ul>
<li><p><em>A list of the shop’s previous purchases is displayed to the
seller.</em></p></li>
</ul></td>
</tr>
<tr class="odd">
<td><em><strong>Negative</strong></em></td>
<td><em>The seller has browsing permissions over the shop’s purchase
history, but the shop doesn’t have any previous purchases.</em></td>
<td><ul>
<li><p><em>An empty list is presented to the seller.</em></p></li>
</ul></td>
</tr>
</tbody>
</table>