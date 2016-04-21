# Node Model

## Struct of Node
````
    NodeID    int
	NodeBits  int
	NodeDesc  string
	NodeDT    string //t.format("2006-01-02")
	NodeGID   int
	NodeHash  string
	NodeLevel int
	NodeType  string
	NodeUID   int
````

## NodeRepository Interface method
````
	Insert(Node) error
	
    Update(Node) error
	
	Delete(int) error
	
	Find(int) (Node, error)
	
	FindByDesc(string) ([]Node, error)
	
	GetInsertStr(Node) (string, error)
	
	GetUpdateStr(Node) (string, error)
	
	GetDeleteStr(int) (string, error)
````