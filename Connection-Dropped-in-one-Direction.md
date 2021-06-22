# Connection Dropped in one Direction

This topic shows an example of a network device that drops packets from the server to the client but not from the client to the server. It will show two different forms of the Keep-Alive exchange failing.

## Client Trace Ending

```
Frame  Time Offset Source IP   Dest IP     Description
------ ----------- ----------- ----------- ---------------------------------------------------------------------------------------------------
--- Normal Keep-Alive exchange
 80879   6.9647240 10.10.10.22 10.10.10.80 TCP:[Keep alive]Flags=...A...., SrcPort=1433, DstPort=57644, PayloadLen=1, Seq=3891874347 - 3891874
 80880   6.9647370 10.10.10.80 10.10.10.22 TCP:[Keep alive ack]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=0, Seq=485443881, Ack=3
 86690   7.1995430 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
 86691   7.2012300 10.10.10.22 10.10.10.80 TCP:[Keep alive ack]Flags=...A...., SrcPort=1433, DstPort=57644, PayloadLen=0, Seq=3891874348, Ack=

--- Abnormal Keep-Alive exchange
562075  37.2233860 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
562176  38.2390200 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
562282  39.2546830 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
562360  40.2567490 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
562582  41.2638740 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
562836  42.2761660 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
563044  43.2773670 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
563132  44.2929670 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
563226  45.2998900 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388
563309  46.3010500 10.10.10.80 10.10.10.22 TCP:[Keep alive]Flags=...A...., SrcPort=57644, DstPort=1433, PayloadLen=1, Seq=485443880 - 48544388

--- Reset the connection because we have determined it is bad
563371  47.3010520 10.10.10.80 10.10.10.22 TCP:[Keep alive ack]Flags=...A.R.., SrcPort=57644, DstPort=1433, PayloadLen=0, Seq=485443881, Ack=3

```

## Server Trace Ending

```
```

## Explanation of What is Happening

