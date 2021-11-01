Before you can use the Referrer SDK, you must establish a connection to the CafeBazaar app using the following steps:

1. Call the getClient() method to create an instance of ReferrerClient class.
1. Call the startConnection() to establish a connection to CafeBazaar.
1. The startConnection() method is asynchronous, so you must override ClientStateListener to receive a callback after startConnection() completes.
1. Override the onReady() method to start your logic for getting referrer content after the referrer client get connected.
1. Override the onError() method to handle any connection issue.

**Note:** The startConnection() has to be called off main thread otherwise it will throw an exception.

The following code demonstrates how to start a connection to the CafeBazaar app:

```
    private val referrerClient: ReferrerClient = ReferrerClient.getClient(application)

    private val stateListener = object : ClientStateListener {

        override fun onReady() {
            getAndConsumeReferrer()
        }

        override fun onError(clientError: ClientError) {
            handleReferrerError(clientError)
        }
    }

    fun onResume() {
        anyScope.launch(Dispatchers.IO) {
            referrerClient.startConnection(stateListener)
        }
    }

    private fun handleReferrerError(referrerError: ClientError) {
        when (referrerError) {
            ClientError.ERROR_BAZAAR_IS_NOT_INSTALL -> {
                 // CafeBazaar client is not installed on user device
            }
            ClientError.ERROR_BAZAAR_IS_NOT_COMPATIBLE -> {
                 // CafeBazaar client version is not compatible for using the referrer SDK
            }
            ClientError.ERROR_SDK_COULD_NOT_CONNECT -> {
                 // Referrer SDK is not able to connect to CafeBazaar client
            }
            ClientError.ERROR_SDK_IS_STARTED -> {
                 // startConnection method is called once before and it is ongoing
            }
            ClientError.ERROR_DURING_GETTING_REFERRER_DETAILS -> {
                 // An error has occurred during getting the referrer content 
            }
            ClientError.ERROR_DURING_CONSUMING_REFERRER ->  {
                 // An error has occurred during consuming the referrer content 
            }
        }
    }
```