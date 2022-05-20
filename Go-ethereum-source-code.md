# Go-Ethereum source code walkthrough 
Source code version: May 15 2022
## Database
#### /ethdb/leveldb/leveldb.go
Below is the real leveldb, field db came from `github.com/syndtr/goleveldb/leveldb`

![Screenshot from 2022-05-20 17-05-42](https://user-images.githubusercontent.com/16336645/169505663-bbb376e8-0640-4e6c-b19f-a34eb2121926.png)

**/ethdb/database.go**: create eth.Database type that leveldb can be cast to
```go
// KeyValueStore contains all the methods required to allow handling different
// key-value data stores backing the high level database.
type KeyValueStore interface {
	KeyValueReader
	KeyValueWriter
	KeyValueStater
	Batcher
	Iteratee
	Compacter
	Snapshotter
	io.Closer
}
// ......
// Database contains all the methods required by the high level database to not
// only access the key-value data store but also the chain freezer.
type Database interface {
	Reader
	Writer
	Batcher
	Iteratee
	Stater
	Compacter
	Snapshotter
	io.Closer
}
```

**/core/rawdb/database.go**: create function that init and cast leveldb to ethdb.Database
```go
// NewDatabase creates a high level database on top of a given key-value data
// store without a freezer moving immutable chain segments into cold storage.
func NewDatabase(db ethdb.KeyValueStore) ethdb.Database {
	return &nofreezedb{KeyValueStore: db}
}
// ......
// NewLevelDBDatabase creates a persistent key-value database without a freezer
// moving immutable chain segments into cold storage.
func NewLevelDBDatabase(file string, cache int, handles int, namespace string, readonly bool) (ethdb.Database, error) {
	db, err := leveldb.New(file, cache, handles, namespace, readonly)
	if err != nil {
		return nil, err
	}
	return NewDatabase(db), nil
}
```

**/node/node.go**: open Database when create node
```go
// OpenDatabase opens an existing database with the given name (or creates one if no
// previous can be found) from within the node's instance directory. If the node is
// ephemeral, a memory database is returned.
func (n *Node) OpenDatabase(name string, cache, handles int, namespace string, readonly bool) (ethdb.Database, error) {
	n.lock.Lock()
	defer n.lock.Unlock()
	if n.state == closedState {
		return nil, ErrNodeStopped
	}

	var db ethdb.Database
	var err error
	if n.config.DataDir == "" {
		db = rawdb.NewMemoryDatabase()
	} else {
		db, err = rawdb.NewLevelDBDatabase(n.ResolvePath(name), cache, handles, namespace, readonly)
	}

	if err == nil {
		db = n.wrapDatabase(db)
	}
	return db, err
}
```

**/eth/backend.go**: When create Ethereum instance, open database
```go
// New creates a new Ethereum object (including the
// initialisation of the common Ethereum object)
func New(stack *node.Node, config *ethconfig.Config) (*Ethereum, error) {
// ...
    chainDb, err := stack.OpenDatabaseWithFreezer("chaindata", config.DatabaseCache, config.DatabaseHandles, config.DatabaseFreezer, "eth/db/chaindata/", false)
// ...
    eth := &Ethereum{
		config:            config,
		merger:            merger,
		chainDb:           chainDb,
		eventMux:          stack.EventMux(),
		accountManager:    stack.AccountManager(),
		engine:            ethconfig.CreateConsensusEngine(stack, chainConfig, &ethashConfig, config.Miner.Notify, config.Miner.Noverify, chainDb),
		closeBloomHandler: make(chan struct{}),
		networkID:         config.NetworkId,
		gasPrice:          config.Miner.GasPrice,
		etherbase:         config.Miner.Etherbase,
		bloomRequests:     make(chan chan *bloombits.Retrieval),
		bloomIndexer:      core.NewBloomIndexer(chainDb, params.BloomBitsBlocks, params.BloomConfirms),
		p2pServer:         stack.Server(),
		shutdownTracker:   shutdowncheck.NewShutdownTracker(chainDb),
    }
// ...
    eth.blockchain, err = core.NewBlockChain(chainDb, cacheConfig, chainConfig, eth.engine, vmConfig, eth.shouldPreserve, &config.TxLookupLimit)
// ...
}
```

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

