# Review of Sam's pull request

<!-- One comment per line: - File.ext:line What is wrong, why it matters, and what to do instead. -->

- DiscountsController.cs:29-30 The code typed by the customer is joined into the SQL, so someone can send a crafted code that returns a made-up 100% discount or reads other data. Please use a Dapper parameter instead: WHERE Code = @Code with new { request.Code }.
- DiscountsController.cs:37 The total comes from the browser, so anyone can edit the request, send total: 0.01 and we save that as the cart total. Please remove Total from the request and calculate it here from the cart we have stored on the server.
- DiscountsController.cs:38 Percent is an int, so 15 / 100 is 0 and SUMMER15 takes nothing off while we tell the customer it was applied. Please use discount.Percent / 100m, round to cents and add a test for 15% of 100 = 85. Fix this together with the total above, otherwise clicking Apply twice could discount twice.
- ApplyDiscount.jsx:10-14 This useEffect has no dependency list, so it runs after every render. Each response sets a new array, which renders again and fetches again, so every open checkout page calls the API non-stop. Please add [cartId] as the second argument so it only runs when the cart changes.
- ApplyDiscount.jsx:22-24 We never check if the request worked. A mistyped code returns a 400 with no total, so we call onTotalChange(undefined) and can break the total on the checkout page. Please check res.ok and only update the total on success, and show a generic error if the request fails or the response is not JSON.
- ApplyDiscount.jsx:34 The message includes the code as typed and we render it as HTML, so a code like <img src=x onerror=alert(1)> runs as script on the checkout page. Please render it as text with <p>{message}</p> and remove the <b> tags from the API messages (DiscountsController.cs:34 and DiscountsController.cs:42).
- DiscountsController.cs:40 I don't see any check that this cart belongs to the caller, so sending another customer's CartId would change their total. Is this covered somewhere else? If not, please verify the owner before saving, and store the applied code on the cart so the same code can't be applied twice.
- DiscountsController.cs:27 There are no tests in this PR. Besides the 15% case, please cover applying the same code twice, an expired code, and a 400 that leaves the total on the page unchanged.
- ApplyDiscount.jsx:11-13 If the suggestions request fails or returns an error object instead of a list, suggested.map can crash the component. Please check res.ok, catch the error and just show no suggestions.
- ApplyDiscount.jsx:30 The button stays active while the request is running, so a double click sends two POSTs. Please disable it until the response arrives, and also when the code is empty.
- DiscountsController.cs:29 Nit: please trim the code, since a pasted " SUMMER15" may be rejected. Also, if we are on SQL Server, Percent is a reserved word and needs brackets: [Percent].
- DiscountsController.cs:26 Nit: codes like SUMMER15 are easy to guess and I don't see a rate limit here. Do we have one at the gateway? If not, it's worth adding one.
- ApplyDiscount.jsx:29 Nit: the input only has a placeholder, so please add a label. Adding role="status" to the message on line 34 would also let screen readers announce the result.
