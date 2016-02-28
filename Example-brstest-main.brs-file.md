### Example main.brs for a brstest channel app
This example is a copy of the main.brs for the brstest channel app used when developing brstestrunner, and so is confirmed to be fully compatible with brstestrunner:
```brightscript
function Main()

    print "###################################################"
    print "                Running unit tests!                "
    print "###################################################"

    BrsTestMain()

    print "###################################################"
    print "                Test suite complete                "
    print "###################################################"

end function

```