![](https://g.gravizo.com/source/guess?https%3A//github.com/YunHsiao/GGJ19/wiki/gravizo-test)
<details> 
<summary></summary>
guess
digraph G {
    layout=dot splines=true compound=true overlap=false fontname="Noto Sans CJK SC"
    node [shape=Mrecord fontname="Source Code Pro"]
    edge [fontname="Noto Sans CJK SC"]

    subgraph cluster_fw {
        style=invis
        ast [label="Asset"]
        cmp [label="Component"]
    }

    mat [label="Material | { defines | properties | <efx> effect}"]
    efx [label="EffectAsset | { techniques | property list | <shd> shader list }"]
    lib [label="ProgramLib | { shader instances | <temp> shader templates }"]

    subgraph cluster_s {
        style=dotted label="auto-generated off-line from effect asset" labelloc=b
        shd [label="ShaderInfo | { name | vert | frag | defines | uniforms | attributes | extensions }"]
    }

    ast -> mat [dir=back arrowtail=empty]
    ast -> efx [dir=back arrowtail=empty]
    lib:temp -> efx:shd [dir=back arrowtail=vee style=dashed label="  register to"]
    efx:shd -> shd [dir=back arrowtail=ediamond]
    mat:efx -> efx [dir=back arrowtail=ediamond]

    rnd [label="RenderableComponent | <mats> materials"]

    cmp -> rnd [dir=back arrowtail=empty]
    rnd:mats -> mat [dir=back arrowtail=ediamond]
}
guess
</details> 