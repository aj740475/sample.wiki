Welcome to the sample wiki!

|項版|大項目名|中項目名||概要|分類|sprint|自動化可否|区分１|区分２|区分２|小項目１|小項目２|中項目担当|小項目担当|RFC番号|参照URL1|参照URL2|参照URL3|作成参考資料|URL|
|1|機能試験|1|各プロトコルの全パラメータ試験|"<正常系>
【試験観点】
パラメータの各フィールド値の動作内容の確認
【確認観点】
勧告動作となること

<異常系>
【試験観点】
各フィールド値の範囲外、未定義値の動作確認
【確認観点】
異常終了すること"|Dynamic routing |sprint3||BGP-4（EBGP前提）|メッセージ|OPEN|-|-|山口|NSSV|||||||
|||||||||※iEGPは対象外||KEEPALIVE|||||||||||
|||||||||||UPDATE|||||||||||
|||||||||||NOTIFICATION|||||||||||
||||||||||パス属性(経路選択)|ORIGIN|||||||||||
|||||||||||AS_PATH|||||||||||
|||||||||||NEXT_HOP|||||||||||
|||||||||||MULTI_EXIT_DISC|||||||||||
|||||||||||LOCAL_PREF|||||||||||
||||||||||BGP状態遷移|Idle|||||||||||
|||||||||||Connect|||||||||||
|||||||||||Active|||||||||||
|||||||||||Opensent|||||||||||
|||||||||||Openconfirm|||||||||||
|||||||||||Established|||||||||||
|||||||sprint3||BGP-4+|パス属性(経路選択)|ORIGIN|||山口|(IPv6対応)|||||||
|||||||||||AS_PATH|||||||||||
|||||||||||MED|||||||||||
|||||||||||MP_REACH_NLRI|||||||||||
|||||||||||LOCAL_PREF|||||||||||
|||||||sprint3||OSPFv2|メッセージ|Hello|-|-|山口|NSSV|1583|http://www.cisco.com/cisco/web/support/JP/102/1020/1020646_1-j.html|||||
|||||||||||DBD|||||2328||||||
|||||||||||LSR|||||||||||
|||||||||||LSU|||||||||||
|||||||||||LSAck|||||||||||
|||||||sprint3||OSPFv3|メッセージ|LSU|-|-|山口|(IPv6対応)|5340||||||
||||||L2|sprint1||VLAN|タグVLAN|ＭＡＣフレーム|-|-|宮平|α|-||||"①シスコ
②一般のページ"|"①http://www.cisco.com/cisco/web/support/JP/docs/SW/CampusLANSWT-Compact/CAT2960-CXSWT/CG/001/Configuring_VLANs.html?bid=0900e4b18477856f#d369262e170a1635
②http://www.infraexpert.com/study/vlanz1.html"|
|||||||sprint1||IEEE802.1q トンネリング|タグVLAN|ＭＡＣフレーム|-|-|宮平|α|3580|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/cdp/configuration/15-mt/cdp-15-mt-book/nm-cdp-secure-cdp.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_8021x/configuration/15-mt/sec-user-8021x-15-mt-book/sec-ieee-c-sess-id.html?bookSearch=true||①一般のページ|①http://www.infraexpert.com/study/vlanz2.html|
|||||||sprint1||native|対応するパラメータがないため、パラメータ試験対象外|-|-|-|宮平|α|-||||①一般のページ|①http://www.infraexpert.com/study/vlanz2.html|
||||||L3|sprint2||IPv4|パケットヘッダ情報|-|-|-|アルファ様|α|"791
1338
1466
1716
1918
3330"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_ipv4/configuration/15-mt/ipv4-15-mt-book/config-ipv4-addr.html|||||
|||||||||||ヘッダ長|||||||||||
|||||||||||サービス種別|||||||||||
|||||||||||データグラム長|||||||||||
|||||||||||識別子|||||||||||
|||||||||||フラグ|||||||||||
|||||||||||フラグメント・オフセット|||||||||||
|||||||||||生存時間(TTL)|||||||||||
|||||||||||プロトコル|||||||||||
|||||||||||チェックサム|||||||||||
|||||||||||送信元アドレス|||||||||||
|||||||||||宛先アドレス|||||||||||
|||||||sprint2||IPv6|パケットヘッダ情報|-|-|-|アルファ様|(IPv6対応)||http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-addrg-bsc-con.html|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-rfcs.html||||
|||||||||||トラフィッククラス|||||||||||
|||||||||||フローラベル|||||||||||
|||||||||||ペイロード長|||||||||||
|||||||||||ネクストヘッダ|||||||||||
|||||||||||ホップリミット|||||||||||
|||||||||||送信元アドレス|||||||||||
|||||||||||宛先アドレス|||||||||||
|||||||||||拡張ヘッダ|||||||||||
||||||Management|sprint1||SNMPv2c|"メッセージ
（マネージャ）"|Get Request|-|-|遠藤|α|"1098
1157
1215
1901
1908
2271
3415
3418"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/15-mt/snmp-15-mt-book/nm-snmp-cfg-snmp-support.html?bookSearch=true|||||
|||||||||||GetNext Request|||||||||||
|||||||||||Set Request|||||||||||
|||||||||||GetBulk Request|||||||||||
||||||||||"メッセージ
（エージェント）"|Get Response|||||||||||
|||||||||||Trap|||||||||||
|||||||||||Inform Request|||||||||||
||||||||||MIB-II 管理|System|sysDescr||||||||||
||||||||||||sysObjectID||||||||||
||||||||||||sysUpTime||||||||||
||||||||||||sysContact||||||||||
||||||||||||sysName||||||||||
||||||||||||sysLocation||||||||||
||||||||||||sysService||||||||||
|||||||||||Interface|ifNumber||||||||||
||||||||||||ifTable||||||||||
||||||||||||ifEntry||||||||||
||||||||||||ifIndex||||||||||
||||||||||||ifDescr||||||||||
||||||||||||ifType||||||||||
||||||||||||ifMTU||||||||||
||||||||||||ifSpeed||||||||||
||||||||||||ifPhysAddress||||||||||
||||||||||||ifAdminStatus||||||||||
||||||||||||ifOperStatus||||||||||
||||||||||||ifLastChange||||||||||
||||||||||||ifInOctets||||||||||
||||||||||||ifInUcastPkts||||||||||
||||||||||||ifInNUcastPkts||||||||||
||||||||||||ifInDiscards||||||||||
||||||||||||ifInErrors||||||||||
||||||||||||ifInUnknownProts||||||||||
||||||||||||ifOutOctets||||||||||
||||||||||||ifOutUcastPkts||||||||||
||||||||||||ifOutNUcastPkts||||||||||
||||||||||||ifOutDiscards||||||||||
||||||||||||ifOutErrors||||||||||
||||||||||||ifOutQLen||||||||||
||||||||||||ifSpecific||||||||||
|||||||sprint1||SNMPv3|"メッセージ
（マネージャ）"|Get Request|-|-|遠藤|α|"1098
1157
1215
1908
2271
2574
3413
3415
3418
3414"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-mng-apps.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/15-mt/snmp-15-mt-book/nm-snmp-cfg-snmp-support.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/snmp/configuration/15-mt/snmp-15-mt-book/nm-snmp-encrypt-snmp-support.html?bookSearch=true|||
|||||||||||GetNext Request|||||||||||
|||||||||||Set Request|||||||||||
|||||||||||GetBulk Request|||||||||||
||||||||||"メッセージ
（エージェント）"|Get Response|||||||||||
|||||||||||Trap|||||||||||
|||||||||||Inform Request|||||||||||
|||||||sprint5||gRPC|||||||||||||
|||||||sprint4||CLI|||||||||||||
|||||||"sprint3
(要確認)"||ICMP|メッセージ|IP:ICMPプロトコル|-|-|山口|α|"792
1828
2281"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipsla/configuration/15-mt/sla-15-mt-book.html|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/15-mt/fhp-15-mt-book/fhp-hsrp-icmp.html?bookSearch=true||||
|||||||sprint5||ICMPリダイレクト|同上|同上|||||上記と同様||||||
|||||||sprint5||syslog|||||||3164|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/esm/configuration/15-mt/esm-15-mt-book/esm-syslog.html|||||
|||||||sprint5||ACL|種別||||宮平||-||||||
|||||||||||拡張ACL|||||||||||
|||||||||||ロック アンド キー（ダイナミック ACL）|||||||||||
|||||||||||IP 名前付き ACL|||||||||||
|||||||||||再帰 ACL|||||||||||
|||||||||||時間範囲を使用する時間ベース ACL|||||||||||
|||||||||||コンテキストベース アクセス制御|||||||||||
|||||||||||認証プロキシ|||||||||||
|||||||||||ターボ ACL|||||||||||
|||||||||||分散型時間ベース ACL|||||||||||
|||||||||||受信 ACL|||||||||||
|||||||||||インフラストラクチャ保護 ACL|||||||||||
|||||||||||トランジット ACL|||||||||||
||||||||||識別方法|番号付き|||||||||||
|||||||||||名前付き|||||||||||
|||||||sprint1||ARP|メッセージ|ARPリクエスト|-|-|宮平|α|"826
1027
1042"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/15-mt/arp-15-mt-book/arp-config-arp.html|||①一般のページ|①http://www.infraexpert.com/study/tcpip2.html|
|||||||||||ARPリプライ|||||||||||
|||||||sprint1||GARP|メッセージ|ARPリクエスト|-|-|宮平|α|5227||||"①一般のページ
②一般のページ"|"①http://www.infraexpert.com/study/tcpip2.html
②http://www.infraexpert.com/study/tcpip3.5.html"|
|||||||||||ARPリプライ|||||||||||
|||||||sprint1||Proxy ARP|メッセージ|ARPリクエスト|-|-|宮平|α|1027|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/15-mt/arp-15-mt-book/arp-config-arp.html#GUID-42FF9655-54E7-42D3-AA22-DF0B416E7CF6|||①一般のページ|①http://www.infraexpert.com/study/tcpip2.html|
|||||||||||ARPリプライ|||||||||||
|||||||sprint2||VPN|対応するパラメータがないため、パラメータ試験対象外|-|-|-|-|-|-||||||
|||||||sprint2||IPsec|IKEｖ2（ISAKMP）|IKE_SA_INIT|-|-|宮平|α|"2401
2402
2404
2406
2407
2408
2409
2460
2474
2511
3576
4109
4302
4306
4308
4869
5685"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-ipsec.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ike2vpn/configuration/15-mt/sec-flex-vpn-15-mt-book/sec-cfg-ikev2-flex.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_pki/configuration/15-mt/sec-pki-15-mt-book/sec-deploy-rsa-pki.html?bookSearch=true|"①一般のページ
②シスコ"|"①http://www.infraexpert.com/study/study10.html
②http://www.cisco.com/cisco/web/support/JP/111/1119/1119270_understanding-ikev2-packet-exch-debug-j.html"|
|||||||||||IKE_AUTH|||||||||||
|||||||||||CREATE_CHILD_SA|||||||||||
|||||||||||INFORMATIONAL|||||||||||
||||||||||メッセージ|AH|||||||||||
|||||||||||ESP|||||||||||
|||||||sprint2||GRE|-|-|-|-|宮平|α|"3147
5845
2784
2890"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-tunnel.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-rfcs.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/configuration/15-mt/ir-15-mt-book/ir-impl-tun.html?bookSearch=true|①一般のページ|①http://www.infraexpert.com/study/rp8gre.htm|
|||||||sprint2||VRF|対応するパラメータがないため、パラメータ試験対象外|対応するパラメータがないため、パラメータ試験対象外|-|-|宮平|α|-||||①一般のページ|①http://www.infraexpert.com/study/mpls5.html|
|||||||sprint1||"VRRPv2,v3"|メッセージ|VRRP advertisement|-|-|宮平|α|"2338
2787
3768"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/15-mt/fhp-15-mt-book/fhp-vrrp.html|||"①一般のページ
②シスコ"|"①http://www.itbook.info/network/vrrp2.html
②http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1S/CG/011/ipapp_vrrp.html?bid=0900e4b1825ae570#32030"|
|||||||sprint5||OpenFlow|||||||||||||
|||2|機能試験|"<正常系>
【試験観点】
機能確認を実施（シーケンスがあるものは、シーケンスを元に試験を実施）
【確認観点】
期待した動作(シーケンス)であること

<異常系>
【試験観点】
各状態からのメッセージ(パケット)受信の動作確認
【確認観点】
異常終了すること"|Dynamic routing |sprint3||"BGP-4（IBGP, EBGP）
※IPv4"|"EBGP．IEGPピアリング，経路配信
経路フィルタ，BGP属性変更"|BGP ルータＩＤ設定|-|-|山口|NSSV|"1772
1773
1774
1930
2519
2858
2918
3392
4271
"|http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_2M_T/CG/002/irg_basic_net.html?bid=0900e4b1826ca001|http://www.3c3cc.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_2M_T/CG/002/irg_overview.html?bid=0900e4b1826ca001|http://www.cisco.com/c/en/us/td/docs/ios/iproute_bgp/configuration/guide/15_1s/irg_15_1s_book/irg_basic_net.html#wp1054058|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_bgp/configuration/15-mt/irg-15-mt-book/irg-bgp4.html||
||||||||||（ＶＲＦなし、ＶＲＦありの２パターンで実施)|ＢＧＰスピーカーおよびピア|||||||||||
|||||||||||BGP 自律システム番号の形式|||||||||||
|||||||||||ＢＧＰピア確立|||||||||||
|||||||||||BGPセッションリセット|||||||||||
|||||||||||BGPルート集約|||||||||||
|||||||||||BGP集約ルートのAS-SET情報生成|||||||||||
|||||||||||ルーティングポリシー変更管理|||||||||||
|||||||||||BGP Conditional Route Injection||||||https://www.alaxala.com/jp/techinfo/archive/manual/AX7800S/HTML/10_10_/APGUIDE/0255.HTM|||||
|||||||||||ＢＧＰピアグループ|||||||||||
|||||||||||ＢＧＰバックドア|||||||||||
|||||||||||ＢＧＰピアとubdateメッセージ|||||||||||
|||||||||||BGP Dynamic Update Group|||||||||||
|||||||||||ピアテンプレート|||||||||||
|||||||||||ピアセッションテンプレート|||||||||||
|||||||||||ピアポリシーテンプレート|||||||||||
|||||||||"BGP-4+
※IPv6"|"EBGP．IEGPピアリング，経路配信
経路フィルタ，BGP属性変更"|BGP ルータＩＤ設定|||||||||||
|||||||||||ＢＧＰスピーカーおよびピア|||||||||||
|||||||||||BGP 自律システム番号の形式|||||||||||
|||||||||||ＢＧＰピア確立|||||||||||
|||||||||||BGPセッションリセット|||||||||||
|||||||||||BGPルート集約|||||||||||
|||||||||||BGP集約ルートのAS-SET情報生成|||||||||||
|||||||||||ルーティングポリシー変更管理|||||||||||
|||||||||||BGP Conditional Route Injection|||||||||||
|||||||||||ＢＧＰピアグループ|||||||||||
|||||||||||ＢＧＰバックドア|||||||||||
|||||||||||ＢＧＰピアとubdateメッセージ|||||||||||
|||||||||||BGP Dynamic Update Group|||||||||||
|||||||||||ピアテンプレート|||||||||||
|||||||||||ピアセッションテンプレート|||||||||||
|||||||||||ピアポリシーテンプレート|||||||||||
|||||||||||経路情報|||||2545/2858||||||
|||||||sprint3||BGP-4（OP-BGP)|コミュニティ|-|-|-|山口|NSSV|https://www.alaxala.com/jp/techinfo/archive/manual/AX5400S/HTML/10_10_/APGUIDE/0427.HTM||||||
||||||||||ルート・リフレクション|(iBGPアドバタイズのため対象外）|||||||||||
||||||||||コンフィデレーション||||||||||||
||||||||||サポート機能のネゴシエーション|IPv4-Unicast経路の送受信/ルート・リフレッシュ等)|||||||||||
||||||||||マルチパス||||||||||||
||||||||||ポリシーグループ||||||||||||
||||||||||ルート・フラップ・ダンピング||||||2439||||||
||||||||||"BGP4 MIB
※IPv4のみ"||||||||||||
||||||||||TCP MD5認証||||||2385||||||
||||||||||グレースフル・リスタート||||||||||||
||||||||||広告用経路生成||||||||||||
||||||||||ノンストップルーティング||||||||||||
||||||||||学習経路数制限||||||||||||
||||||||||インタフェースダウン時の外部ピア即時切断機能||||||||||||
||||||||||4バイト AS 番号||||||||||||
|||||||sprint3||BGP-4エラー処理|ヘッダエラー|-|-|-|山口|NSSV|||||||
||||||||||メッセージエラー||||||||||||
||||||||||ホールドタイマーの期限切れエラー||||||||||||
||||||||||FSMエラー処理||||||||||||
||||||||||停止処理(エラーnotificationｔ)||||||||||||
||||||||||BGP接続の衝突検出||||||||||||
|||||||sprint3||OSPFv2|リンクステート アルゴリズム|-|-|-|山口|NSSV||http://www.cisco.com/cisco/web/support/JP/100/1000/1000430_1.html|||||
||||||||||最短パス アルゴリズム||||||||||||
||||||||||エリアと境界ルータ||||||||||||
||||||||||OSPF 認証||||||||||||
||||||||||バックボーンと Area 0||||||||||||
||||||||||仮想リンク||||||||||||
||||||||||ネイバー||||||||||||
||||||||||隣接関係 ||||||||||||
||||||||||NBMA での DR および neighbor コマンドの回避||||||||||||
||||||||||OSPF とルート集約||||||||||||
||||||||||スタブ エリア||||||||||||
||||||||||OSPF へのルートの再配布||||||||||||
||||||||||他のプロトコルへの OSPF の再配布||||||||||||
||||||||||OSPF にデフォルト ルートを挿入する方法||||||||||||
|||||||sprint3||OSPFv3|OSPFv3 の LSA タイプ |-|-|-|山口|NSSV|"1583
2401
2402
2406
3137
4552
5187
5340
5838
"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/iproute_ospf/configuration/15-sy/iro-15-sy-book/ip6-route-ospfv3.html?referring_site=RE&pos=1&page=http://www.cisco.com/c/en/us/support/docs/ip/ip-version-6-ipv6/112100-ospfv3-config-guide.html|http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1M_T/CG/015/ip6-ospf.html?bid=0900e4b1827e14e9||||
||||||||||OSPFv3 の NBMA||||||||||||
||||||||||OSPFv3 の強制的な SPF||||||||||||
||||||||||高速コンバージェンス - LSA および SPF スロットリング||||||||||||
||||||||||OSPFv3 でのロード バランシング||||||||||||
||||||||||OSPFv3 へのアドレスのインポート||||||||||||
||||||||||IPsec を使用した OSPFv3 認証サポート||||||||||||
||||||L2|sprint1||VLAN|スイッチ種別|アクセスポート|-|-|宮平|α|-||||"①シスコ
②一般のページ"|"①http://www.cisco.com/cisco/web/support/JP/docs/SW/CampusLANSWT-Compact/CAT2960-CXSWT/CG/001/Configuring_VLANs.html?bid=0900e4b18477856f#d369262e170a1635
②http://www.infraexpert.com/study/vlanz1.html"|
|||||||||||トランクポート|||||||||||
||||||||||アクセスポート種別|スタティックVLAN|||||||||||
|||||||||||ダイナミックVLAN|||||||||||
||||||||||トランクポート種別|トランクリンクあり|||||||||||
|||||||||||トランクリンクなし|||||||||||
||||||||||トランキングプロトコル|IEEE802.1q|||||||||||
|||||||sprint1||IEEE802.1q トンネリング|種別|nativeVLAN（タグなしフレーム）|-|-|宮平|α|3580|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/cdp/configuration/15-mt/cdp-15-mt-book/nm-cdp-secure-cdp.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_usr_8021x/configuration/15-mt/sec-user-8021x-15-mt-book/sec-ieee-c-sess-id.html?bookSearch=true||①一般のページ|①http://www.infraexpert.com/study/vlanz2.html|
|||||||||||タグVLAN（タグありフレーム）|||||||||||
|||||||sprint1||native|トランクリンク上でタグを付加せず送受信を行う。||-|-|宮平|α|-||||①一般のページ|①http://www.infraexpert.com/study/vlanz2.html|
||||||L3|sprint2||IPv4|IPネットワークサブネッティング|クラスA：サブネット：255.0.0.0|-|-|α|α|||||||
||||||||||||別ネットワーク|通信不可なことを確認|||||||||
|||||||||||クラスB：サブネット：255.255.0.0|同一ネットワーク|通信可能なことを確認|||||||||
||||||||||||別ネットワーク|通信不可なことを確認|||||||||
|||||||||||クラスC：サブネット：255.255.255.0|同一ネットワーク|通信可能なことを確認|||||||||
||||||||||||別ネットワーク|通信不可なことを確認|||||||||
|||||||||||クラスD：サブネット：255.255.255.254|同一ネットワーク|通信可能なことを確認|||||||||
||||||||||||別ネットワーク|通信不可なことを確認|||||||||
||||||||||IPネットワーク・アドレス割り当て|正常割り当て時|異なるアドレスを割り当て||||||||||
|||||||||||異常割り当て時|同一アドレスを割り当て||||||||||
||||||||||"クラスレスドメイン間ルーティング（CIDR)
プレフィックス"|192.168.48.xx/20|"192.168.48.xx/20
同一のクラスレスドメイン"|通信可能なことを確認|||||||||
||||||||||||"192.168.49.xx/20
異なるクラスレスドメイン"|通信不可なことを確認|||||||||
|||||||||||192.168.48.254/31|"192.168.48.254/31
同一のクラスレスドメイン"|通信可能なことを確認|||||||||
||||||||||||"192.168.48.255/31
異なるクラスレスドメイン"|通信不可なことを確認|||||||||
||||||||||経路選択(ルーティング)|ICMP|||||||||||
|||||||||||UDP|||||||||||
|||||||||||TCP|||||||||||
|||||||||||IPsec|||||||||||
|||||||||||SNMP|||||||||||
|||||||||||BGP|||||||||||
|||||||||||OSPF|||||||||||
||||||||||パケットの断片化と再構築|断片化|||||||||||
|||||||||||再構築|||||||||||
|||||||sprint2||IPv6|ユニキャストアドレス|グローバルアドレス|-|-|α|α|||||||
|||||||||||リンクローカルアドレス|||||||||||
||||||||||近隣探索|ICMP|||||||||||
||||||||||アドレス自動設定|RouterAdvertisement|||||||||||
||||||Management|sprint1||SNMPv2c|マネージャ <=> エージェント間通信|"OID情報取得要求
(1)GetRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|-|-|遠藤|α|||||||
|||||||||||"OID情報取得要求（複数参照）
(1)GetNextRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||||||||||
|||||||||||"OID情報取得要求(一括参照要求)
(1)GetBulkRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||||||||||
|||||||||||"OID情報更新要求
(1)SetRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||||||||||
|||||||||||"状態通知
Trap（エージェント->マネージャ）"|||||||||||
|||||||||||"状態通知
(1)Inform Request（エージェント->マネージャ）
(2)Response(マネージャ->エージェント)"|||||||||||
|||||||||SNMPv3|マネージャ <=> エージェント間通信|"OID情報取得要求
(1)GetRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||遠藤||||||||
|||||||||||"OID情報取得要求（複数参照）
(1)GetNextRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||||||||||
|||||||||||"OID情報取得要求(一括参照要求)
(1)GetBulkRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||||||||||
|||||||||||"OID情報更新要求
(1)SetRequest(マネージャ->エージェント)
(2)GetResponse（エージェント->マネージャ）"|||||||||||
|||||||||||"状態通知
Trap（エージェント->マネージャ）"|||||||||||
|||||||||||"状態通知
(1)Inform Request（エージェント->マネージャ）
(2)Response(マネージャ->エージェント)"|||||||||||
||||||||||セキュリティレベル（USM）|"noAuthNoPriv
認証なし、且つ暗号化なし"|||||||||||
|||||||||||"authNoPriv
認証あり（MD5 or SHA）、且つ暗号化なし"|||||||||||
|||||||||||"authPriv
認証あり（MD5 or SHA）、且つ暗号化あり（DES or AES）"|||||||||||
|||||||sprint5||gRPC|||||||||||||
|||||||sprint4||CLI|||||||||||||
||||||その他|"sprint3
(要確認)"||ICMP|ping機能||-|-|山口|α|862|http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1S/CG/004/sla_icmp_echo.html?bid=0900e4b1825ae630|||||
|||||||||※PMTU Discoveryは|traceroute機能||-|-|||862|http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1S/CG/004/sla_icmp_pathecho.html?bid=0900e4b1825ae630|||||
|||||||||　 個別に抽出|PMTU Discovery機能|||||||http://changineer.info/ccie/cisco_security/icmp_ping_traceroute.html|||||
|||||||||ICMPリダイレクト|||||||792|http://www.cisco.com/cisco/web/support/JP/100/1007/1007865_43-j.html|||||
|||||||sprint5||syslog|||||||3164|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/esm/configuration/15-mt/esm-15-mt-book/esm-syslog.html|||||
|||||||sprint5||ACL|標準ACL|IP パケットの送信元アドレスと ACLで設定されたアドレスを比較して、トラフィックの制御を行う。|||宮平||-||||||
||||||||||拡張ACL|IP パケットの送信元および宛先アドレスと ACLで設定されたアドレスを比較して、トラフィックの制御を行う。|||||||||||
||||||||||ロック アンド キー（ダイナミック ACL）|ACLを適用しているルータのインターフェースに対して、クライアントからtelnetを行って認証が成功することで、一定時間はそのルータを通過することが出来るACLエントリが、既存の拡張ACLに動的に追加される。|||||||||||
||||||||||IP 名前付き ACL|標準および拡張ACLに名前を付与する。|||||||||||
||||||||||再帰 ACL|"上位層セッションの情報に基づいてIPパケットをフィルタリングする。
※拡張名前付きIPACLのみ定義可能。"|||||||||||
||||||||||時間範囲を使用する時間ベース ACL|日および曜日の特定の時間を指定する時間範囲に基づくアクセス制御を行う。|||||||||||
||||||||||コメント付き IP ACL エントリ|標準または拡張ACLにコメント付与する。|||||||||||
||||||||||コンテキストベース アクセス制御|CBACにより検出・管理されたステート情報をもとにファイアウォールのアクセスリストに一時的な開口部を作成する。|||||||||||
|||||||||||開口部を作成するために、トラフィック開始フローの方向にリストを設定し、許容されるセッションのリターントラフィックと追加データ接続を許可する。|||||||||||
||||||||||認証プロキシ||||||||||||
||||||||||ターボ ACL||||||||||||
||||||||||分散型時間ベース ACL||||||||||||
||||||||||受信 ACL||||||||||||
||||||||||インフラストラクチャ保護 ACL||||||||||||
||||||||||トランジット ACL||||||||||||
|||||||sprint1||ARP|宛先のMACアドレスからIPアドレスの取得|-|-|-|宮平|α|"826
1027
1042"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/15-mt/arp-15-mt-book/arp-config-arp.html|||"①一般のページ
②シスコ"|"①http://www.infraexpert.com/study/tcpip2.html
②http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/15-mt/arp-15-mt-book/arp-config-arp.html#GUID-C02757E6-1AA7-440E-BA32-60FF961627A3"|
||||||||||ARPキャッシング|スタティックエントリ|||||||||||
|||||||||||ダイナミックエントリ|||||||||||
|||||||sprint1||GARP|自身に設定されているMACアドレスから自身のIPアドレスの取得|-|-|-|宮平|α|5227||||①一般のページ|①http://www.infraexpert.com/study/tcpip3.5.html|
||||||||||同一セグメントのネットワーク機器上のARPキャッシュの更新||||||||||||
|||||||sprint1||Proxy ARP|別のマシンに当てられたARP要求に応答する|-|-|-|宮平|α|1027|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipaddr_arp/configuration/15-mt/arp-15-mt-book/arp-config-arp.html#GUID-42FF9655-54E7-42D3-AA22-DF0B416E7CF6|||①シスコ|①http://www.cisco.com/cisco/web/support/JP/100/1007/1007873_5-j.html|
|||||||sprint2||VPN|VPNプロトコル|Ipsec|-|-|宮平|α|-||||"①一般のページ
②シスコ"|"①http://www.infraexpert.com/study/study10.html
②http://www.cisco.com/cisco/web/support/JP/100/1001/1001958_how_vpn_works.html"|
|||||||||||GRE|||||||||||
|||||||||||GRE over IPSec |||||||||||
|||||||sprint2||"Ipsec
"|"認証方式
(トンネルモード
 ESP+IKe2)"|RSAデジタル署名|-|-|宮平|α|"2401
2402
2404
2406
2407
2408
2409
2460
2474
2511
3576
4109
4302
4306
4308
4869
5685"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-ipsec.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_ike2vpn/configuration/15-mt/sec-flex-vpn-15-mt-book/sec-cfg-ikev2-flex.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/sec_conn_pki/configuration/15-mt/sec-pki-15-mt-book/sec-deploy-rsa-pki.html?bookSearch=true|"①一般のページ
②シスコ"|"①http://www.infraexpert.com/study/study10.html
②http://www.cisco.com/cisco/web/support/JP/111/1119/1119270_understanding-ikev2-packet-exch-debug-j.html"|
|||||||||||共有キーメッセージ整合性コード|||||||||||
|||||||||||DSSデジタル署名|||||||||||
|||||||||||事前共有秘密鍵|||||||||||
|||||||||||RSA暗号化|||||||||||
|||||||||||改良型RSA暗号化|||||||||||
|||||||||||ElGama暗号化|||||||||||
|||||||||||改良型ElGama暗号化|||||||||||
|||||||||||ECDSA署名|||||||||||
||||||||||暗号化方式|DES（初期化ベクトル：64）|||||||||||
||||||||||"(トンネルモード
 ESP+IKe2)"|DES|||||||||||
|||||||||||トリプルDES暗号化|||||||||||
|||||||||||RC5|||||||||||
|||||||||||IDEA|||||||||||
|||||||||||CAST|||||||||||
|||||||||||BLOWFISH|||||||||||
|||||||||||トリプルIDEA|||||||||||
|||||||||||DES（初期化ベクトル：32）|||||||||||
|||||||||||NULL暗号化アルゴリズム|||||||||||
|||||||||||AES暗号分ブロック連鎖モード|||||||||||
|||||||||||AESカウンタモード|||||||||||
||||||||||AHプロトコル|AH+IKe2|||||||||||
|||||||||||AH+ESP+IKe2|||||||||||
|||||||sprint2||GRE|トンネリングコンポーネント|Transport Protocol|-|-|宮平|α|"3147
5845
2784
2890"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-tunnel.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-rfcs.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/configuration/15-mt/ir-15-mt-book/ir-impl-tun.html?bookSearch=true|①一般のページ|①http://www.infraexpert.com/study/rp8gre.htm|
|||||||||||Passenger Protocol|||||||||||
|||||||||||Carrier Protocol|||||||||||
||||||||||キープアライブ|－|||||||||||
|||||||||GRE(IPv6）|トンネリングモード|ipv6ip|||宮平||"3147
5845
2784
2890"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-tunnel.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipv6/configuration/15-2mt/ipv6-15-2mt-book/ip6-rfcs.html?bookSearch=true|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/interface/configuration/15-mt/ir-15-mt-book/ir-impl-tun.html?bookSearch=true|"①シスコ
"|①http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1M_T/CG/011/ip6-tunnel.html?bid=0900e4b182530486#37891|
|||||||||||gre ip|||||||||||
|||||||||||ipv6ip auto-tunnel|||||||||||
|||||||||||ipv6ip 6to4|||||||||||
|||||||||||ipv6ip isatap|||||||||||
||||||||||デュアルスタック|"IPv6, IPv4混在"|||||||||||
|||||||sprint1||VRRPv2|IPアドレス|IPv4|-|-|宮平|α|"2338
2787
3768"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/15-mt/fhp-15-mt-book/fhp-vrrp.html|||"①一般のページ
②シスコ"|"①http://www.itbook.info/network/vrrp2.html
②http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1S/CG/011/ipapp_vrrp.html?bid=0900e4b1825ae570#32030"|
||||||||||マスタールータとバックアップルータの設定||||||||||||
||||||||||バックアップルータをマスタールータに切り替え||||||||||||
||||||||||ロードシェアリングの実施||||||||||||
|||||||sprint1||VRRPv3|IPアドレス|IPv4|-|-|宮平|α|"2338
2787
3768"|http://www.cisco.com/c/en/us/td/docs/ios-xml/ios/ipapp_fhrp/configuration/15-mt/fhp-15-mt-book/fhp-vrrp.html|||"①一般のページ
②シスコ
③一般のページ"|"①http://www.itbook.info/network/vrrp2.html
②http://www.cisco.com/cisco/web/support/JP/docs/CIAN/IOS/IOS15_1S/CG/011/ipapp_vrrp.html?bid=0900e4b1825ae570#32030
③https://yurmagccie.wordpress.com/2015/08/07/virtual-router-redundancy-protocol/"|
|||||||||||IPv6|||||||||||
||||||||||マスタールータとバックアップルータの設定||||||||||||
||||||||||バックアップルータをマスタールータに切り替え||||||||||||
||||||||||ロードシェアリングの実施||||||||||||
|||||||sprint2||VRF|複数のルーティングテーブルの作成|-|-|-|宮平|α|-||||①一般のページ|①http://www.infraexpert.com/study/mpls5.html|
||||||||||作成したルーティングテーブルごとに各プロトコル試験の実施|各プロトコルの項目で実施|||||||||||
|||||||sprint5||OpenFlow|||||||||||||
|||||||sprint1||システム冗長化|ACT-SBY同期|"【正常系】
ACT-SBY同一の情報更新が行われること"|-|-|遠藤|α|||||||
|||||||||||"【異常系】
設定のロールバックが行われ、ACT-SBY共に情報が更新されないこと"|||||||||||
|||3|各機能間の組み合わせ試験|"<正常系>
【試験観点】
機能間で同時に動作させ、組み合わせた状態での各機能の動作確認を実施
(BGP+ipsec、VRF+RIP等  機能が関連するものを抽出し組み合わせの動作確認を実施)
【確認観点】
機能連携による期待したパケット内容、及びシーケンスであること"|||||||||||||||||
|2|性能試験|1|性能測定|"【試験観点】
基本設計基準書の諸元値を網羅しているかを確認
【確認観点】
基本設計書の性能要件を満たすこと"|||||||||||||||||
|3|負荷試験|1|長時間運用試験|"【試験観点】
運用を想定し、長時間の動作を確認
【確認観点】
・基本設計書の信頼性要件を満たすこと
・基本設計書の保守運用要件を満たすこと"|||||||||||||||||
|||2|過負荷試験|"【試験観点】
諸元値を超えた負荷での動作確認
【確認観点】
・過負荷後に正常に動作すること"|||||||||||||||||
|4|障害試験|1|障害試験|"【試験観点】
サーバ故障発生時の動作確認
【確認観点】
基本設計書の異常時運用に従うこと"|||||||||||||||||
|5|加速試験|1|加速試験|"【試験観点】
サーバ上のリソース不足発生時の動作確認
【確認観点】
基本設計書の異常時運用に従うこと（要確認）"|||||||||||||||||
|6|受入れ試験|1|受入れ試験|"【試験観点】
基本設計書のユースケースの動作確認
【確認観点】
基本設計書のユースケースに従うこと"||||Ipsec Gateway|||||||||||||
|||||||||BGP Router|||||||||||||
|7|ドキュメント確認|1|インストール手順確認|"【試験観点】
サーバの立ち上げ手順を確認
【確認観点】
手順に従いサーバが正常に立ち上がること"|||||||||||||||||
|||2|復旧手順確認|"【試験観点】
障害発生時の復旧手順確認
【確認観点】
手順に従いサーバが正常に復旧できること"|||||||||||||||||
||||||||||||||||||||||
||※セキュリティ試験を実施すべきか整理が必要||||||||||||||||||||
||||||||||||||||||||||
||||||||||||||||||||||
||||||||||||||||||||||
||||||||||||||||||||||
||||||||||||||||||||||
||||||||||||||||||||||
||||||||||||||||||||||
