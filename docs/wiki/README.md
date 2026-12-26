# Wiki source

Pages for the [GitHub Wiki](https://github.com/WooRepo/worldshaper/wiki), in GitHub Wiki format (`[[Page Name]]` links, `_Sidebar.md`). Start at [Home](Home.md).

To publish: create any page in the GitHub Wiki tab once, then:

```bash
git clone https://github.com/WooRepo/worldshaper.wiki.git
cp docs/wiki/*.md worldshaper.wiki/ && rm worldshaper.wiki/README.md
cd worldshaper.wiki && git add . && git commit -m "Add wiki" && git push
```
