# Welcome to the pyramid_oereb wiki!

Here you will find project management information. The documentation of the software in turn is maintained within the project sources and published separately (see project starting page for more information).

* [[Do a new release]]

# The pyramid_oereb user group

<table>
    <thead>
        <tr>
            <th>
                <sub>Canton</sub>
            </th>
            <th>
                <sub>pyramid_oereb Version</sub>
            </th>
            <th>
                <sub>python Version</sub>
            </th>
             <th>
                <sub>Umgebung</sub>
            </th>
            <th>
                <sub>Web Service (example)</sub>
            </th>
            <th>
                <sub>Dynamic Client (solution)</sub>
            </th>
            <th>
                <sub>Static Extract Solution (Version)</sub>
            </th>
            <th>
                <sub>Static Extract Example</sub>
            </th>
            <th>
                <sub>OEREBlex (API Version)</sub>
            </th>
            <th>
                <sub>Multilingual</sub>
            </th>
            <th>
                <sub>Contact</sub>
            </th>
            <th>
                <sub>Represented By</sub>
            </th>
            <th>
                <sub>Instance Maintained By</sub>
            </th>
        </tr>
    </thead>
    <tbody>
               <tr>
            <td>
                <sub><a href="https://ag.ch/oereb">Aargau (AG)</a></sub>
            </td>
            <td>
                <sub>2.5.6</sub>
            </td>
            <td>
                <sub>3.12</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://api.geo.ag.ch/v2/oereb/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://api.geo.ag.ch/v2/oereb/extract/xml?EGRID=CH945223779948">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://apps.geo.ag.ch/oereb/client">Client (Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>2.5.6 (mfp 3.30)</sub>
            </td>
            <td>
                <sub><a href="https://api.geo.ag.ch/v2/oereb/extract/pdf/?EGRID=CH432377529890&_dc=1700143042110&LANG=de">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.3)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Thomas Marti / Simone Stirnimann</sub>
            </td>
            <td>
                <sub>-</sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Appenzell Innerrhoden (AI)</sub>
            </td>
            <td>
                <sub>2.4.5</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub>Kubernetes</sub>
            </td>
            <td>
                <sub><a href="https://oereb.ai.ch/ktai/wsgi/oereb/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://oereb.ai.ch/ktai/wsgi/oereb/extract/xml?EGRID=CH274177695915">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.ai.ch/">Client</a></sub>
                <sub><a href="https://oereb.ai.ch/ktai/wsgi/oereb/extract/url?EGRID=CH274177695915">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(~ 2.4.2)</sub>
            </td>
            <td>
                <sub><a href="https://oereb.ai.ch/ktai/wsgi/oereb/extract/pdf?EGRID=CH274177695915">PDF</sub>
            </td>
            <td>
                <sub>Yes (1.2.2)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Ruben Grossmann (dev, GEOINFO)</sub>
                <sub>Peter Mayrhofer (dev, GEOINFO)</sub>
            </td>
            <td>
                <sub>Etienne Grüebler (org, GEOINFO)</sub>
            </td>
            <td>
                <sub><a href="https://www.geoinfo.ch/">GEOINFO</a></sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Appenzell Ausserrhoden (AR)</sub>
            </td>
            <td>
                <sub>2.4.5</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub>Kubernetes/sub>
            </td>
            <td>
                <sub><a href="https://www.oereb.ar.ch/ktar/wsgi/oereb/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://www.oereb.ar.ch/ktar/wsgi/oereb/extract/xml?EGRID=CH507735091315">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.ar.ch">Client</a></sub>
                <sub><a href="https://oereb.ar.ch/ktar/wsgi/oereb/extract/url?EGRID=CH507735091315">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(~ 2.4.2)</sub>
            </td>
            <td>
                <sub><a href="https://www.oereb.ar.ch/ktar/wsgi/oereb/extract/pdf?EGRID=CH507735091315">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.2)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Ruben Grossmann (dev, GEOINFO)</sub>
                <sub>Peter Mayrhofer (dev, GEOINFO)</sub>
            </td>
            <td>
                <sub>Etienne Grüebler (org, GEOINFO)</sub>
            </td>
            <td>
                <sub><a href="https://www.geoinfo.ch/">GEOINFO</a></sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub><a href="https://www.baselland.ch/politik-und-behorden/direktionen/volkswirtschafts-und-gesundheitsdirektion/amt-fur-geoinformation/geoportal">Basel-Landschaft (BL)</a></sub>
            </td>
            <td>
                <sub>2.5.0</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.bl.ch/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://oereb.geo.bl.ch/extract/xml/?egrid=CH238278492791">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.bl.ch">Client</a></sub>
                <sub><a href="https://oereb.geo.bl.ch/extract/url/?egrid=CH238278492791">(Link)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(Version 2.4.2)</sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.bl.ch/extract/pdf/?egrid=CH238278492791">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.4)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Michael Müller</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Basel-Stadt (BS)</sub>
            </td>
            <td>
                <sub>2.5.4</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub><a href="https://api.oereb.bs.ch/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://api.oereb.bs.ch/extract/xml/?EGRID=CH116790897231">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.bs.ch">Client</a></sub>
                <sub><a href="https://api.oereb.bs.ch/extract/url/?EGRID=CH198970136775">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(Version 2.4.2, mfp: 3.31.5)</sub>
            </td>
            <td>
                <sub><a href="https://api.oereb.bs.ch/extract/pdf/?EGRID=CH198970136775">PDF</a></sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Anne Maier</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Bern (BE)</sub>
            </td>
            <td>
                <sub>2.5.6</sub>
            </td>
            <td>
                <sub>3.12</sub>
            </td>
            <td>
                <sub>Kubernetes</sub>
            </td>
            <td>
                <sub><a href="https://www.oereb2.apps.be.ch/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://www.oereb2.apps.be.ch/extract/xml?egrid=CH173510804618">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oerebview.apps.be.ch">Client</a></sub>
                <sub><a href="https://www.oereb2.apps.be.ch/extract/url?egrid=CH173510804618">(Link)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>2.5.6 (mfp 3.31.5)</sub>
            </td>
            <td>
                <sub><a href="https://www.oereb2.apps.be.ch/extract/pdf?egrid=CH173510804618">PDF</a></sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Yes (de/fr)</sub>
            </td>
            <td>
                <sub>Peter Schär / Bernard Kessler</sub>
            </td>
            <td>
                <sub>Peter Schär</sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Graubünden (GR)</sub>
            </td>
            <td>
                <sub>2.5.1</sub>
            </td>
            <td>
                <sub>3.12</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.gr.ch/oereb/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://oereb.geo.gr.ch/oereb/extract/xml?EGRID=CH367786689741">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.gr.ch">Client</a></sub>
                <sub><a href="https://oereb.geo.gr.ch/oereb/extract/url?EGRID=CH367786689741"></a>(Link)</sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(3.30.2)</sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.gr.ch/oereb/extract/pdf?EGRID=CH367786689741">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.2)</sub>
            </td>
            <td>
                <sub>Yes (de/it/rm)</sub>
            </td>
            <td>
                <sub>Mira Weirather & Cornelia Nussberger</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>Self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Glarus (GL)</sub>
            </td>
            <td>
                <sub>2.4.4</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://map.geo.gl.ch/oereb/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://map.geo.gl.ch/oereb/extract/xml/?EGRID=CH692277336937">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://map.geo.gl.ch/?realty">Client</a></sub>
                <sub><a href="#">(?)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
            </td>
            <td>
                <sub><a href="https://map.geo.gl.ch/oereb/extract/xml/?EGRID=CH692277336937">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.3)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Viktor Holdener</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>?</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Jura (JU)</sub>
            </td>
            <td>
                <sub>2.5.5</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://geo.jura.ch/crdppf_server/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://geo.jura.ch/crdppf_server/extract/xml?EGRID=CH285944067416">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://geo.jura.ch/crdppf/">Client</a></sub>
                <sub><a href="https://github.com/SIT-Jura/jura_crdppf">(Link Github)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(2.4.2)</sub>
            </td>
            <td>
                <sub><a href="https://geo.jura.ch/crdppf_server/extract/pdf?EGRID=CH285944067416">PDF</a></sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Marc Iskandar</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Neuchâtel (NE)</sub>
            </td>
            <td>
                <sub>2.5.1</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub>Docker Container auf Linux Server</sub>
            </td>
            <td>
                <sub><a href="https://sitn.ne.ch/crdppf/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://sitn.ne.ch/crdppf/extract/xml/?egrid=CH848749790063">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://sitn.ne.ch/crdppf/">Link Geoportal</a></sub>
                <sub><a href="https://github.com/sitn/crdppf_core">(Link Github)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>Pyramid_oereb_mfp 2.2.5 (mfp 3.29.4)</sub>
            </td>
            <td>
                <sub><a href="https://sitn.ne.ch/crdppf/extract/pdf/?egrid=CH848749790063">PDF</a></sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Yes, but not officially maintained</sub>
            </td>
            <td>
                <sub>François Voisard</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>St.Gallen (SG)</sub>
            </td>
            <td>
                <sub>2.4.5</sub>
            </td>
            <td>
                <sub>3.9</sub>
            </td>
            <td>
                <sub>Kubernetes</sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.sg.ch/ktsg/wsgi/oereb/capabilities/xml">Capabilites</a></sub>
                <sub><a href="https://oereb.geo.sg.ch/ktsg/wsgi/oereb/extract/xml?EGRID=CH297977929184">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.sg.ch/">Client</a></sub>
                <sub><a href="https://oereb.geo.sg.ch/ktsg/wsgi/oereb/extract/url?EGRID=CH297977929184">(Example)</sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(~ 2.4.2)</sub>
            </td>
            <td>
                <sub><a href="https://oereb.geo.sg.ch/ktsg/wsgi/oereb/extract/pdf?EGRID=CH297977929184">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.2)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Ruben Grossmann (dev, GEOINFO)</sub>
                <sub>Peter Mayrhofer (dev, GEOINFO)</sub>
            </td>
            <td>
                <sub>Etienne Grüebler (org, GEOINFO)</sub>
            </td>
            <td>
                <sub><a href="https://www.geoinfo.ch/">GEOINFO</a></sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Schwyz (SZ)</sub>
            </td>
            <td>
                <sub>2.5.5</sub>
            </td>
            <td>
                <sub>3.11</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://map.geo.sz.ch/oereb/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://map.geo.sz.ch/oereb/extract/xml?IDENTDN=SZ0200001372&NUMBER=975">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://map.geo.sz.ch/s/86Zpdo">Link Geoportal</a></sub>
                <sub><a href="https://map.geo.sz.ch/oereb/extract/url?IDENTDN=SZ0200001372&NUMBER=975">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(3.31.5)</sub>
            </td>
            <td>
                <sub><a href="https://map.geo.sz.ch/oereb/extract/pdf?IDENTDN=SZ0200001372&NUMBER=975">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.2)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Marleen Schulze</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Ticino (TI)</sub>
            </td>
            <td>
                <sub>2.4.6</sub>
            </td>
            <td>
                <sub>3.11</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://map.geo.ti.ch/oereb2/capabilities/xml/">Capabilities</a></sub>
                <sub><a href="https://map.geo.ti.ch/oereb2/extract/xml/?egrid=CH270787210274">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="crdpp.geo.ti.ch">Link</a></sub>
                <sub><a href="https://map.geo.ti.ch/oereb2/extract/url/?egrid=CH270787210274">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>v3.28</sub>
            </td>
            <td>
                <sub><a href="https://map.geo.ti.ch/oereb2/extract/pdf/?egrid=CH270787210274">Link</a></sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub><a href="mailto:marco.tommasini@ti.ch">Marco Tommasini</a></sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub><a href="mailto:luca.lopomo@ti.ch">Luca Lopomo</a></sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Zug (ZG)</sub>
            </td>
            <td>
                <sub>2.5.6</sub>
            </td>
            <td>
                <sub>3.13</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://oereb.zg.ch/oereb/capabilities/xml/">Capabilities</a></sub>
                <sub><a href="https://oereb.zg.ch/oereb/extract/xml?EGRID=CH590674966554">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://zugmap.ch/bmcl/?project=ZugMap.ch&legend=%C3%96REB-Kataster&rotation=0.00&scale=129088&center=2684000,1223566">Link</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.zg.ch/oereb/extract/pdf?EGRID=CH590674966554">PDF</a></sub>
            </td>
            <td>
                <sub>Yes (1.2.3)</sub>
            </td>
            <td>
                <sub>No</sub>
            </td>
            <td>
                <sub>Urs Mäder, Pascal Arnet</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>self</sub>
            </td>
        </tr>
        <tr>
            <td>
                <sub>Fürstentum Liechtenstein (FL)</sub>
            </td>
            <td>
                <sub>2.0.0</sub>
            </td>
            <td>
                <sub>(vermutlich) 3.6 oder höher</sub>
            </td>
            <td>
                <sub>Docker Container</sub>
            </td>
            <td>
                <sub><a href="https://oerebstage.llv.li/oereb_server/capabilities/xml">Capabilities</a></sub>
                <sub><a href="https://oereb.llv.li//oereb_service/extract/xml/?IDENTDN=FL0200000045&NUMBER=381">(Example)</a></sub>
            </td>
            <td>
                <sub><a href="https://oereb.llv.li/oereb_client/?lang=de&map_x=2759000.000&map_y=1224000.000&map_zoom=0">Link</a></sub>
            </td>
            <td>
                <sub><a href="https://github.com/openoereb/pyramid_oereb_mfp">pyramid_oereb_mfp</a></sub>
                <sub>(?)</sub>
            </td>
            <td>
                <sub><a href="https://oereb.llv.li//oereb_service/extract/pdf/?IDENTDN=FL0200000045&NUMBER=381">PDF</a></sub>
            </td>
            <td>
                <sub>? (?)</sub>
            </td>
            <td>
                <sub>?</sub>
            </td>
            <td>
                <sub>Peter Jehle</sub>
            </td>
            <td>
                <sub></sub>
            </td>
            <td>
                <sub>?</sub>
            </td>
        </tr>
    </tbody>
</table>    
 
