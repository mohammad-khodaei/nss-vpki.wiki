# Introduction
In order to communicate with NSS-VPKI, you can follow the steps below to configure and setup your client. In order to communicate, NSS-VPKI uses XMLRPC, a remote procedure call function. Google protocol buffer is used to serialize, deserialize and the compression on the messages.

# Protocol Buffer
Using Google Protocol-Buffer, one can communicate with the system in almost every language, as stated in [official website](https://developers.google.com/protocol-buffers/docs/reference/other). Before start sending the requests to the PKI, follow this link to read more about Google Protocol Buffer: [Tutorials for Developers](https://developers.google.com/protocol-buffers/docs/tutorials). You can also add the plugin into your IDE in [Netbeans](http://plugins.netbeans.org/plugin/15724/protocol-buffers-netbeans-plugin), or [Eclipse](https://code.google.com/p/protobuf-dt/). Since generating the classes from .proto file would happen only once, it suffices to generate it using the command. If it takes time to integrate the plugin, you can skip it.

**NOTE: For the installation of Xtext in Eclipse, ONLY install Xbase, Xtext Runtime and Xtext SDK of 2.4.2 version (instead of 2.3).**

The interfaces to the PKI is located: [here](https://github.com/mohammad-khodaei/nss-vpki/blob/master/interfaces/interfaces.proto). Download this .proto file and compile the interface according to your desired language. You can compile and generate the corresponding classes either through the command, or the installed plugin in the IDE. Check [Protocol Buffer Tutorial](https://developers.google.com/protocol-buffers/docs/tutorials) for more information.

# Communication
The communication to NSS-VPKI is through XMLRPC, available for every programming language. The libraries can be downloaded from [xmlrpc-c](http://xmlrpc-c.sourceforge.net/) for C/C++, [Apache XML-RPC](http://ws.apache.org/xmlrpc/) for Java and [android-xmlrpc](https://code.google.com/p/android-xmlrpc/) for Android. A simple example is also availabe in [XML-RPC for C/C++ (Xmlrpc-c)](http://sourceforge.net/p/xmlrpc-c/code/HEAD/tree/trunk/examples/cpp/sample_add_client_complex.cpp).

**NOTE: At the moment, please ignore certificate and host name verification (i.e., accept any) as illustrated in the following links:** [C/C++](http://stackoverflow.com/questions/12283237/ignore-certificate-verification-for-self-signed-certificate-in-c), [Java](http://ws.apache.org/xmlrpc/ssl.html), [Android](http://stackoverflow.com/questions/9004222/what-change-in-xml-rpc-in-android-application-to-use-https-communication/9063005#9063005). You can also ignore it in case of using Browsers; Chrome strictly block it and gives you an error (ERR_SSL_VERSION_OR_CIPHER_MISMATCH). You may use Firefox to consider it as an exception. 

**Accessing the VMs:** To access the virtual machines, you need to be connected to the VPN network of KTH, see also http://www.lan.kth.se/vpn/vpn.html. These are the steps for Ubuntu: 

*  sudo apt-get install network-manager-vpnc-gnome
*  Network settings -> + -> Choose a VPN Connection Type -> vpnc
*  In the Editing tab
 *  Connection Name: KTH
 *  Gateway: vpn.lan.kth.se
 *  Username: <username>@KTH.SE
 *  UserPassword: <eduroam\_pass> [Saved instead of Always Ask]
 *  Groupname: KTH-IPSEC
 *  GroupPass: unkna-krb [Saved instead of Always Ask]

*  In the Advanced Tab: 
 *  Routes: 172.31.212.0/24
 *  Mark: Use this connection only for resources on its network

**Note: If you are within the campus and have wired Internet connection, you do not need to use VPN.**



## Servers Details
LTCA, Long-Term Certificate Authority, is the responsible authority to issue voucher, ticket, and X.509 certificates. PCA, Pseudonymous Certificate Authority, is responsible for issuing pseudonymous certificates. There are two servers, acting as load-balancer to distribute the workload among the servers appropriately. You can send your request directly to a specific server. The Root-CA's and servers' certificates are available [certificates](https://github.com/mohammad-khodaei/nss-vpki/blob/master/Certificates/Certificates.zip).

* LTCA-1
  * 172.31.212.119
  * LTCA_SERVER_URL = https://172.31.212.119/cgi-bin/ltca
  * LTCA_METHOD_NAME = ltca.operate
* LTCA-2
  * 172.31.212.125
  * LTCA_SERVER_URL = https://172.31.212.125/cgi-bin/ltca
  * LTCA_METHOD_NAME = ltca.operate
* LTCA-LOAD-BALANCER
  * 172.31.212.114
  * LTCA_SERVER_URL = https://172.31.212.114/cgi-bin/ltca
  * LTCA_METHOD_NAME = ltca.operate

* PCA-1
  * 172.31.212.102
  * PCA_SERVER_URL = https://172.31.212.102/cgi-bin/pca
  * PCA_METHOD_NAME = pca.operate
* PCA-2
  * 172.31.212.121
  * PCA_SERVER_URL = https://172.31.212.121/cgi-bin/pca
  * PCA_METHOD_NAME = pca.operate
* PCA-3
  * 172.31.212.100
  * PCA_SERVER_URL = https://172.31.212.100/cgi-bin/pca
  * PCA_METHOD_NAME = pca.operate
* PCA-4
  * 172.31.212.126
  * PCA_SERVER_URL = https://172.31.212.126/cgi-bin/pca
  * PCA_METHOD_NAME = pca.operate
* PCA-5
  * 172.31.212.113
  * PCA_SERVER_URL = https://172.31.212.113/cgi-bin/pca
  * PCA_METHOD_NAME = pca.operate
* PCA-LOAD-BALANCER
  * 172.31.212.122
  * PCA_SERVER_URL = https://172.31.212.122/cgi-bin/ltca
  * PCA_METHOD_NAME = pca.operate

* RA
  * Private: 192.168.100.4
  * RA_SERVER_URL = https://192.168.100.4/cgi-bin/ra
  * RA_METHOD_NAME = ra.operate


## LTCA Operational Code
The code numbers below show the request and response type to communicate with the servers. In each request and response, there is a field called: ReqType or ResType. The client identifies a valid Request-Type while the servers replies with the corresponding Response-Type. For example, if you want to receive a Voucher, the client sends 120 in the ReqType of the request while LTCA responses with 121 in the ResType.

    REQ_VOUCHER_VEHICLE_TO_LTCA_USING_PROTO_BUFF                        120
    RES_VOUCHER_LTCA_TO_VEHICLE_USING_PROTO_BUFF                        121
    REQ_X509_CERT_REQ_VEHICLE_TO_LTCA_USING_PROTO_BUFF                  122
    RES_ISSUE_X509_CERT_LTCA_TO_VEHICLE_USING_PROTO_BUFF                123
    REQ_X509_CERT_VALIDATION_VEHICLE_TO_LTCA_USING_PROTO_BUFF           124
    RES_X509_CERT_VALIDATION_LTCA_TO_VEHICLE_USING_PROTO_BUFF           125
    REQ_NATIVE_TICKET_VEHICLE_TO_LTCA_USING_PROTO_BUFF                  126
    RES_NATIVE_TICKET_LTCA_TO_VEHICLE_USING_PROTO_BUFF                  127
    REQ_FOREIGN_TICKET_VEHICLE_TO_LTCA_USING_PROTO_BUFF                 128
    RES_FOREIGN_TICKET_LTCA_TO_VEHICLE_USING_PROTO_BUFF                 129

## PCA Operational Code
    REQ_NATIVE_PSNYM_CERT_VEHICLE_TO_PCA_USING_PROTO_BUFF               220
    RES_NATIVE_PSNYM_CERT_PCA_TO_VEHICLE_USING_PROTO_BUFF               221
    NATIVE_PSNYM_CERT_ACK_OK_VEHICLE_TO_PCA_USING_PROTO_BUFF            222
    REQ_PSNYM_CRL_VEHICLE_TO_PCA_USING_PROTO_BUFF                       223
    RES_PSNYM_CRL_PCA_TO_VEHICLE_USING_PROTO_BUFF                       224
    REQ_UPGRADING_SYS_CONFIG_CLIENT_TO_PCA_USING_PROTO_BUFF             225
    RES_UPGRADING_SYS_CONFIG_PCA_TO_CLIENT_USING_PROTO_BUFF             226
    REQ_PSNYM_OCSP_VEHICLE_TO_PCA_USING_PROTO_BUFF                      227
    RES_PSNYM_OCSP_PCA_TO_VEHICLE_USING_PROTO_BUFF                      228

# How to make a request
As demonstrated here, the protocol buffer message should be serialized and encoded in Base64 format ([see encoding and decoding Base64 with C++](http://renenyffenegger.ch/notes/development/Base64/Encoding-and-decoding-base-64-with-cpp)) before sending to the servers. The client should specify the first parameter in XMLRPC as ReqType while the second parameter as the serialized encoded protocol buffer message. The details of each field is pinpointed in [Tutorial](https://github.com/mohammad-khodaei/nss-vpki/wiki/Tutorial).

## C/C++ APIs
    interfaces::msgVoucherReq_V2LTCA stV2LTCA;
    
    stV2LTCA.set_ireqtype(REQ_VOUCHER_VEHICLE_TO_LTCA_USING_PROTO_BUFF);
    stV2LTCA.set_strusername(strUserName);
    stV2LTCA.set_strpwd(strPwd);
    stV2LTCA.set_stremailaddress(strEmailAddress);
    stV2LTCA.set_strcaptcha(strCapcha);
    iNonce = m_cmnUtils.getRnd();
    stV2LTCA.set_inonce(iNonce);
    stV2LTCA.set_ttimestamp(tTimeStamp);
    
    std::string strSerialized;
    if (!stV2LTCA.SerializeToString(&strSerialized)) {
           fprintf(stderr, "\nThe serialization failed on voucher request. "
    }
    
    strSerializedOutputData = encodeBase64(strSerialized, strSerialized.length());
    
    ...
    
    xmlrpc_c::paramList serverMethodParams;
    serverMethodParams.add(xmlrpc_c::value_int(iReqType));
    serverMethodParams.add(xmlrpc_c::value_string(strSerializedOutputData));
    
    ...
    
## Java APIs
    msgVoucherReq_V2LTCA.Builder voucherReq = msgVoucherReq_V2LTCA.newBuilder();
    
    voucherReq.setIReqType(reqType);
    voucherReq.setStrUserName(strUserName);
    voucherReq.setStrPwd(strPassword);
    voucherReq.setStrEmailAddress(strEmailAddress);
    voucherReq.setStrCaptcha(strCaptcha);
    voucherReq.setINonce(iNonce);
    voucherReq.setTTimeStamp(tTimeStamp);
    
    String encodedReq = Base64.encodeToString(voucherReq.build().toByteArray(), Base64.NO_WRAP);
    
    String response = (String) ltcaClient.call("ltca.operate", reqType, encodedReq);
    
## Python APIs
