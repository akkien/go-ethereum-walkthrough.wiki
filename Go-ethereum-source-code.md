# Go-Ethereum source code walkthrough 
Source code version: May 15 2022
## Database
#### /trie/database.go
![Screenshot from 2022-05-19 23-18-33](https://user-images.githubusercontent.com/16336645/169349377-f1b19c4b-9996-4893-b025-9fe5bcb5d05a.png)


#### /core/state/database
![Screenshot from 2022-05-19 23-22-12](https://user-images.githubusercontent.com/16336645/169349952-cb46ed3b-8498-4170-86f5-5ef44df73cf6.png)
![Screenshot from 2022-05-19 23-24-28](https://user-images.githubusercontent.com/16336645/169350369-513bf2f3-39b8-4a63-a5de-b9e3a5828296.png)

#### /core/state/statedb.go
```sh
// Package state provides a caching layer atop the Ethereum state trie.
```
![Screenshot from 2022-05-19 23-30-08](https://user-images.githubusercontent.com/16336645/169351419-1fe35b13-7153-4239-bc4a-52e77b49ddd1.png)

