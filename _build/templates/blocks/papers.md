<# profile README "Code for Papers": every publication with a repo, in publications.yml order,
   including other versions (also_published) with their own repo, which pubs_all leaves out #>
<% for p in publications if p.repo is defined and p.get('show', True) %>
- [<< p.repo >>](https://github.com/ajsteinmetz/<< p.repo >>): << r.sentences([r.text(p.title)]) >> << r.pub_short_venue(p) >>.
<% endfor %>
