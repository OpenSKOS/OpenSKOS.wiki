#### *Truncation*

Truncation of the search term can be applied for both the Labels and the Notes using the standard Lucene wildcards '?' and '*'. Because the editor shows interim results, it is possible to start typing the first letters of the search term followed by a '*', after which a letter can be typed in each time. The search results are automatically refreshed, as usual with autocomplete functionality. For example: enter: 'mos *' and a whole list of Concepts that match is shown. Add a 'z': 'mosz *' and now only the list with Moszkoviczen remains.

<table>
  <tr>
    <td>Type of data Search</td>
    <td>index</td>
    <td>Truncation</td>
    <td>Wildcards</td>
    <td>Boolean operators</td>
    <td>Free text search</td>
  </tr>
  <tr>
    <td>Labels

 (skos: prefLabel, skos: altLabel, skos: hiddenLabel)</td>
    <td>Labels are indexed, including all punctuation marks and spaces.</td>
    <td>Yes, both left, middle and right truncation (use wildcards). </td>
    <td>? = single character
* = zero or more characters

NB Apply to the full label (including punctuation marks and spaces) in which the wildcard occurs. </td>
    <td>No, due to the way of processing in the search index.</td>
    <td>No</td>
  </tr>
  <tr>
    <td>Notes

(skos: note, skos: changeNote, skos: definition, skos: editorialNote, skos: example, skos: historyNote and skos: scopeNote)</td>
    <td>Notes are indexed in the standard way (tokenization) = Breaking text into smaller tokens by to cut on spaces, points and commas.</td>
    <td>Yes, both left, middle and right truncation (use wildcards). 
</td>
    <td>? = single character
* = zero or more characters

NB Apply only for the word in which the wildcard occurs. </td>
    <td>Yes, AND, OR and NOT can be used. Use of parentheses is also permitted. (a word) OR (another word)</td>
    <td>Yes</td>
  </tr>
</table>
