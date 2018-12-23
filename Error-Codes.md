# Marketplace Error Codes and Http Codes
The json body error code is always prefixed by the http status code:

## Unauthorized (401)
* MissingToken: 4011
* InvalidToken: 4012
* InvalidApiKey: 4013
* TOSMissingOrOldToken: 4014

## NotFound (404)
* App: 4041
* Offer: 4042
* Order: 4043
* PublicKey: 4044
* OfferCapReached: 4045

## RequestTimeout: (408)
* OpenOrderExpired: 4081

## Conflict: (409)
* ExternalOrderAlreadyCompleted: 4091
* ExternalEarnOfferByDifferentUser: 4092
* CompletedOrderCantTransitionToFailed: 4093

## InternalServerError: (500)
* OpenedOrdersOnly: 5001
* OpenedOrdersUnreturnable: 5002

## BadRequest: (400)
* UnknownSignInType: 4001
* WrongJwtAlgorithm: 4002
* InvalidPollAnswers: 4003
* InvalidExternalOrderJwt: 4004
* InvalidJwtSignature: 4005
* JwtKidMissing: 4006
* MaxWalletsExceeded: 4007
* InvalidWalletAddress: 4008
* ExpiredJwt: 4009
* InvalidJwtIssuedTime: 40010
* MissingFieldJWT: 40011

## TooManyRequests: (429)
* Registrations: 4291
* Amounts: 4292