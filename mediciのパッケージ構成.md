main  
　∟ constant  
　∟ db  
　∟ entity  
　∟ manager  
　∟ repository  
　∟ request  
　∟ response  
　∟ service  
　∟ vo  
　server.go  
***  
### server.go
メインクラス コントローラー  
- serviceパッケージしか呼ぶことができない.
- responseパッケージ配下の戻り値しか受け取ることできない.  
  
### service  
server.goとそれ以外を繋ぐ  
- service内から別serviceを呼び出すのはNG.  
- serviceはrepository、managerを呼び出すことが可能.  
- responseパッケージ配下の戻り値しか返すことができない.   
  
### manager
複数のserviceで共有されるようなロジックなど  
  
### entity
DBのデータ構造とgoの構造体を繋ぐモデル  
  
### repository  
CRUDの操作を行う  
1entityにつき1repository  
  
### vo
DBのデータ構造とは一致しないが、処理をする上で便利なデータ構造があればvoに定義する  
  
### request  
クライアントからのリクエスト  
  
### response  
クライアントへのレスポンス  
  
### db  
DBの情報を保持している  
実装する上であまり意識する必要はないはず  
  
### constant  
定数の定義  