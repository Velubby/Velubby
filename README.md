```go
 _  _  ____  __    _  _  ____  ____  _  _ 
/ )( \(  __)(  )  / )( \(  _ \(  _ \( \/ )
\ \/ / ) _) / (_/\) \/ ( ) _ ( ) _ ( )  / 
 \__/ (____)\____/\____/(____/(____/(__/  

package main

import "fmt"

const motto = "sleep more, code less"

type Profile struct {
	Name string
	Site string
}

func main() {
	p := Profile{Name: "velubby", Site: "velubby.my.id"}
	fmt.Println(p.Name)
	fmt.Println(p.Site)
	fmt.Println(motto)
}
```
