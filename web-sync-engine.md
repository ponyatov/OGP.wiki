
![Alt text](https://g.gravizo.com/source/graphviz?https%3A%2F%2Fgithub.com%2Fponyatov%2FOGP%2Fwiki%2Fweb-sync-engine)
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


