The Bible Classes are not required. They're just an ORM-style convenience for working with data. 


<dl>
<dt><a href="#Entity">Entity</a></dt>
<dd></dd>
<dt><a href="#BibleEntity">BibleEntity</a></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#Bible">Bible</a> : <code>undefined</code></dt>
<dd></dd>
</dl>

<a name="Entity"></a>

## Entity
**Kind**: global class
<a name="new_Entity_new"></a>

### new Entity(data, bibleService)

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> \| <code>string</code> | <p>full data object returned from api, or the id of a bible</p> |
| bibleService | <code>BibleService</code> \| <code>string</code> | <p>the BibleService, or the apikey that could be used to instantiate a service</p> |

<a name="BibleEntity"></a>

## BibleEntity
**Kind**: global class

* [BibleEntity](#BibleEntity)
    * [new BibleEntity(data, bible)](#new_BibleEntity_new)
    * [.bible](#BibleEntity+bible) : [<code>Bible</code>](#Bible)

<a name="new_BibleEntity_new"></a>

### new BibleEntity(data, bible)

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | <p>Some sort of response data</p> |
| bible | [<code>Bible</code>](#Bible) | <p>A Bible object</p> |

<a name="BibleEntity+bible"></a>

### bibleEntity.bible : [<code>Bible</code>](#Bible)
**Kind**: instance property of [<code>BibleEntity</code>](#BibleEntity)
**Access**: public
<a name="Bible"></a>

## Bible : <code>undefined</code>
**Kind**: global typedef

