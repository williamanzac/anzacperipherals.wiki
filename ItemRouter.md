


##API##
<dl>
<dt>Peripheral Type</dt>
<dd>itemrouter</dd>
</dl>

###Method Summary###
<table>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<tr>
<td><a href="#contents()"><code>contents()</code></a></td>
<td>Will return a table containing the uuid and count of each item in the internal cache.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#contents(direction)"><code>contents(direction)</code></a></td>
<td>Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#contents(dir, direction)"><code>contents(dir, direction)</code></a></td>
<td>Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block and limited the examined slot to those accessible from `side` side.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#extractFrom(amount, fromDir, itemstack)"><code>extractFrom(amount, fromDir, itemstack)</code></a></td>
<td>Extract `amount` number of items with `uuid` from the inventory connected to `fromDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#extractFrom(amount, fromDir, itemstack, extractSide)"><code>extractFrom(amount, fromDir, itemstack, extractSide)</code></a></td>
<td>Extract `amount` number of items with `uuid` from the `side` side of the inventory connected to `fromDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#routeTo(amount, toDir)"><code>routeTo(amount, toDir)</code></a></td>
<td>Transfer `amount` number of items from the internal cache to the inventory connected on `toDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#routeTo(amount, insertDir, toDir)"><code>routeTo(amount, insertDir, toDir)</code></a></td>
<td>Transfer `amount` number of items from the internal cache to the `side` side of the inventory connected on `toDir` side.</td>
</tr>
</tr>
</table>

###Method Details###
<a name="contents()"></a>
<code>table contents()</code>
Will return a table containing the uuid and count of each item in the internal cache.
<dl>
<dt>Returns</dt>
<dd>A table of the internal contents.</dd>
</dl>

<a name="contents(direction)"></a>
<code>table contents(direction)</code>
Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block.
<dl>
<dt>Parameters</dt>
<dd><code>direction</code> which side of this block to examine the inventory of.</dd>
<dt>Returns</dt>
<dd>A table of the contents of the connected inventory.</dd>
</dl>

<a name="contents(dir, direction)"></a>
<code>table contents(dir, direction)</code>
Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block and limited the examined slot to those accessible from `side` side.
<dl>
<dt>Parameters</dt>
<dd><code>dir</code> which side of the inventory to examine.</dd>
<dd><code>direction</code> which side of this block to examine the inventory of.</dd>
<dt>Returns</dt>
<dd>A table of the contents of the connected inventory.</dd>
</dl>

<a name="extractFrom(amount, fromDir, itemstack)"></a>
<code>number extractFrom(amount, fromDir, itemstack)</code>
Extract `amount` number of items with `uuid` from the inventory connected to `fromDir` side.
<dl>
<dt>Parameters</dt>
<dd><code>amount</code> the number of items to extract.</dd>
<dd><code>fromDir</code> which side of this block to extract from.</dd>
<dd><code>itemstack</code> the uuid of the items to extract.</dd>
<dt>Returns</dt>
<dd>The actual number of items extracted.</dd>
</dl>

<a name="extractFrom(amount, fromDir, itemstack, extractSide)"></a>
<code>number extractFrom(amount, fromDir, itemstack, extractSide)</code>
Extract `amount` number of items with `uuid` from the `side` side of the inventory connected to `fromDir` side.
<dl>
<dt>Parameters</dt>
<dd><code>amount</code> the number of items to extract.</dd>
<dd><code>fromDir</code> which side of this block to extract from.</dd>
<dd><code>itemstack</code> the uuid of the items to extract.</dd>
<dd><code>extractSide</code> which side of the inventory to extract from.</dd>
<dt>Returns</dt>
<dd>The actual number of items extracted.</dd>
</dl>

<a name="routeTo(amount, toDir)"></a>
<code>number routeTo(amount, toDir)</code>
Transfer `amount` number of items from the internal cache to the inventory connected on `toDir` side.
<dl>
<dt>Parameters</dt>
<dd><code>amount</code> the number of items to transfer.</dd>
<dd><code>toDir</code> the side the inventory is connected to.</dd>
<dt>Returns</dt>
<dd>the actual number of items transferred.</dd>
</dl>

<a name="routeTo(amount, insertDir, toDir)"></a>
<code>number routeTo(amount, insertDir, toDir)</code>
Transfer `amount` number of items from the internal cache to the `side` side of the inventory connected on `toDir` side.
<dl>
<dt>Parameters</dt>
<dd><code>amount</code> the number of items to transfer.</dd>
<dd><code>insertDir</code> the side the inventory to insert the items from.</dd>
<dd><code>toDir</code> the side the inventory is connected to.</dd>
<dt>Returns</dt>
<dd>the actual number of items transferred.</dd>
</dl>

