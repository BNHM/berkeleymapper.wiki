# Adding Vector Layers to BerkeleyMapper

Here is an example of how to insert KMZ, KML, or JSON:
```
<gisdata>
     <layer title="Test GEOJson" legend="1" active="1" url="http://ucjeps.berkeley.edu/">
          <![CDATA[https://raw.githubusercontent.com/BNHM/berkeleymapper/master/test.json ]]>
     </layer>
     <layer title="California counties" legend="1" active="1" url="http://ucjeps.berkeley.edu/">
          <![CDATA[ http://ucjeps.berkeley.edu/c_county.kmz ]]>
     </layer>
     <layer title="Jepson Ecoregions (California)" legend="1" active="1" url="http://ucjeps.berkeley.edu/">
          <![CDATA[ http://ucjeps.berkeley.edu/jepcodes-v7.kmz ]]>
     </layer>
</gisdata>
```
