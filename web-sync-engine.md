![Alt text](https://g.gravizo.com/source/custom_mark10?https://github.com/ponyatov/OGP/wiki/web-sync-engine)
<details> 
<summary></summary>
custom_mark10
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
custom_mark10
</details>
