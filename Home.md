This repo is used by the Web Payments Working Group to discuss encryption and digital signatures for use with Payment Request API.

Proposals:
 * [Encryption](https://github.com/w3c/webpayments-crypto/wiki/Encryption)
 * [Signatures](https://github.com/w3c/webpayments-crypto/wiki/Signatures)

Questions? Write <public-payments-wg@w3.org>

# Background and Acknowledgments

@oyiptong made a well received proposal at TPAC 2017 for [Encrypted Card](https://github.com/w3c/webpayments-methods-tokenization/wiki/encrypted_card). It was proposed that we could investigate the generalisation of this for all payment methods and a group discussed this at a breakout session. The participants were Manu Sporny, Dave Longley, John Best and Andre Lyver. Further to this Cyril Vignet and Matt Saxon discussed a refinement of the data model that was amenable to delivery by a Payment Handler alone (with no changes to the PR or PH specs/implementation) and also easy componentisation in line with discussions at TPAC regarding avoiding a monolithic WebPayments API.
