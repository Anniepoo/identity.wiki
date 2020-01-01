# Multiple Accounts

if you have multiple accounts you should be able to be signed in to several at once -
google is an annoying counterexample

# Email vs user name

https://twitter.com/jensimmons/status/1212067683283480582


DEVELOPERS. WHY ARE YOU NOT REQUIRING EMAIL CONFIRMATION?

Because marketers can show you a graph that shows conversion increases if you don’t require it. I have fought this fight and lost.

Just a thought: Maybe email addresses shouldn't be used as usernames at all. It has all sorts of negative security and privacy effects. (Unfortunately, those effects are also most of the reason it's such a tempting solution.)

These services should also provide "disavow" links so that I can disassociate my email address from the account, similar to one-click unsubscribe links.

But also, there's "someone gets to read books for free" and there's "someone has all your money and all your data." Some businesses do without confirmation because the benefits (to them) outweigh the drawbacks. Some... very much shouldn't.

Google ignore the use of periods in their emails. 99.99% of websites register that as a new email. Because of that I’ve had SSN’s, tax info, receipts, banking info, statements.. I’ll be first to sign that petition to get companies to start requiring email confirmation.

Email confirmation also doesn't solve that problem unless the confirmation token received is used in contexr of their authenticated session. I've seen some where any recipient could click the URL.

You aren't following the point. I am not saying verification can't work. I'm saying it can be implemented badly with the result that it appears like a proper verification, but actually isn't one, and can still leave someone with an active account yo which someone else has access.

Sure it does. If you verify it before they can connect or enter any sensitive or important data.

These services should also provide "disavow" links so that I can disassociate my email address from the account, similar to one-click unsubscribe links.

# activation email must demand user is logged in

When you send someone a token via email and they click it, the server should be checking the client passing it has an active session token from the target account (or els force a login to get one). Otherwise an erroneous recipient can click it and will have access to the account.

Ah! I'm annie@gmail.com but I fumble finger and put diggie@gmail.com . u click activation link, then perform password reset, which sends the reset email to your account.  You're saying the activation link should be to a page that demands session token or login.

The real problem is when more product development happens down the road that builds on a "verified" email addy as a security credential if it was never strictly implemented that way.

# changing account email

I was thinking about this recently. I think many services make you confirm your email address on sign up. But I can't think of the last time I changed my email address and had to reconfirm it anywhere