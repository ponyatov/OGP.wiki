## web sync engine

* https://forum.nim-lang.org/t/6280#39539

![Alt text](https://g.gravizo.com/source/custom_mark10?https%3A%2F%2Fgithub.com%2Fponyatov%2FDRY%2Fwiki%2Fweb-sync-engine)
<details> 
<summary></summary>
```
custom_mark10
  digraph G {
    size ="4,4";
    main [shape=box];
    main -> parse [weight=8];
    parse -> execute;
    main -> init [style=dotted];
    main -> cleanup;
    execute -> { make_string; printf};
    init -> make_string;
    edge [color=red];
    main -> printf [style=bold,label="100 times"];
    make_string [label="make a string"];
    node [shape=box,style=filled,color=".7 .3 1.0"];
    execute -> compare;
  }
custom_mark10
```
</details>

![](https://g.gravizo.com/source/graphviz?https%3A%2F%2Fgithub.com%2Fponyatov%2FDRY%2Fwiki%2Fweb-sync-engine)
<details> 
<summary></summary>
graphviz
digraph {
    
    subgraph cluster_Back {
        model -> view -> sDOM
        controller -> model
        
        {rank = same; sDOM; view; }
    }
    
    subgraph cluster_Front {
        sDOM -> sync [label="document\nupdate"]
        sync [label="sync\nengine"];
        sync -> DOM [label="rewrite"]
        sync -> controller [label="UI events"]
    }
}
graphviz
</details>


