


##API##
<dl>
<dt>Peripheral Type</dt>
<dd>craftingrouter</dd>
</dl>

###Method Summary###
<table>
<tr>
<th>Return Type</th>
<th>Method and Description</th>
</tr>
<tr>
<tr>
<td></td>
<td><a href="#clear()"><code>clear()</code></a> Clears the current recipe.</td>
</tr>
</tr>
<tr>
<tr>
<td>table</td>
<td><a href="#contents()"><code>contents()</code></a> Will return a table containing the uuid and count of each item in the internal cache.</td>
</tr>
</tr>
<tr>
<tr>
<td>table</td>
<td><a href="#contents(direction)"><code>contents(direction)</code></a> Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block.</td>
</tr>
</tr>
<tr>
<tr>
<td>table</td>
<td><a href="#contents(dir, direction)"><code>contents(dir, direction)</code></a> Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block and limited the examined slot to those accessible from `side` side.</td>
</tr>
</tr>
<tr>
<tr>
<td></td>
<td><a href="#craft(side)"><code>craft(side)</code></a> </td>
</tr>
</tr>
<tr>
<tr>
<td></td>
<td><a href="#craft(side, inputDir)"><code>craft(side, inputDir)</code></a> </td>
</tr>
</tr>
<tr>
<tr>
<td>number</td>
<td><a href="#extractFrom(amount, fromDir, itemstack)"><code>extractFrom(amount, fromDir, itemstack)</code></a> Extract `amount` number of items with `uuid` from the inventory connected to `fromDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td>number</td>
<td><a href="#extractFrom(amount, fromDir, itemstack, extractSide)"><code>extractFrom(amount, fromDir, itemstack, extractSide)</code></a> Extract `amount` number of items with `uuid` from the `side` side of the inventory connected to `fromDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td>craftingrecipe</td>
<td><a href="#getRecipe()"><code>getRecipe()</code></a> </td>
</tr>
</tr>
<tr>
<tr>
<td>boolean</td>
<td><a href="#hasIngredients()"><code>hasIngredients()</code></a> </td>
</tr>
</tr>
<tr>
<tr>
<td>boolean</td>
<td><a href="#hasValidRecipe()"><code>hasValidRecipe()</code></a> </td>
</tr>
</tr>
<tr>
<tr>
<td>number</td>
<td><a href="#routeTo(amount, toDir)"><code>routeTo(amount, toDir)</code></a> Transfer `amount` number of items from the internal cache to the inventory connected on `toDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td>number</td>
<td><a href="#routeTo(amount, insertDir, toDir)"><code>routeTo(amount, insertDir, toDir)</code></a> Transfer `amount` number of items from the internal cache to the `side` side of the inventory connected on `toDir` side.</td>
</tr>
</tr>
<tr>
<tr>
<td>boolean</td>
<td><a href="#setRecipe(recipe)"><code>setRecipe(recipe)</code></a> </td>
</tr>
</tr>
</table>

###Event Summary###
* [item_route](#item_route)

###Method Detail###
<a name="clear()"></a>

####clear####
Clears the current recipe.

<a name="contents()"></a>

####contents####
Will return a table containing the uuid and count of each item in the internal cache.
<dl>
<dt>Returns</dt>
<dd>A table of the internal contents.</dd>
</dl>

<a name="contents(direction)"></a>

####contents####
Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block.
<dl>
<dt>Parameters</dt>
<dd><code>direction</code> which side of this block to examine the inventory of.</dd>
<dt>Returns</dt>
<dd>A table of the contents of the connected inventory.</dd>
</dl>

<a name="contents(dir, direction)"></a>

####contents####
Will return a table containing the uuid and count of each item in the inventory connected to `direction` side of this block and limited the examined slot to those accessible from `side` side.
<dl>
<dt>Parameters</dt>
<dd><code>dir</code> which side of the inventory to examine.</dd>
<dd><code>direction</code> which side of this block to examine the inventory of.</dd>
<dt>Returns</dt>
<dd>A table of the contents of the connected inventory.</dd>
</dl>

<a name="craft(side)"></a>

####craft####

<dl>
<dt>Parameters</dt>
<dd><code>side</code> </dd>
</dl>

<a name="craft(side, inputDir)"></a>

####craft####

<dl>
<dt>Parameters</dt>
<dd><code>side</code> </dd>
<dd><code>inputDir</code> </dd>
</dl>

<a name="extractFrom(amount, fromDir, itemstack)"></a>

####extractFrom####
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

####extractFrom####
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

<a name="getRecipe()"></a>

####getRecipe####

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="hasIngredients()"></a>

####hasIngredients####

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="hasValidRecipe()"></a>

####hasValidRecipe####

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="routeTo(amount, toDir)"></a>

####routeTo####
Transfer `amount` number of items from the internal cache to the inventory connected on `toDir` side.
<dl>
<dt>Parameters</dt>
<dd><code>amount</code> the number of items to transfer.</dd>
<dd><code>toDir</code> the side the inventory is connected to.</dd>
<dt>Returns</dt>
<dd>the actual number of items transferred.</dd>
</dl>

<a name="routeTo(amount, insertDir, toDir)"></a>

####routeTo####
Transfer `amount` number of items from the internal cache to the `side` side of the inventory connected on `toDir` side.
<dl>
<dt>Parameters</dt>
<dd><code>amount</code> the number of items to transfer.</dd>
<dd><code>insertDir</code> the side the inventory to insert the items from.</dd>
<dd><code>toDir</code> the side the inventory is connected to.</dd>
<dt>Returns</dt>
<dd>the actual number of items transferred.</dd>
</dl>

<a name="setRecipe(recipe)"></a>

####setRecipe####

<dl>
<dt>Parameters</dt>
<dd><code>recipe</code> </dd>
<dt>Returns</dt>
<dd></dd>
</dl>


###Event Detail###

<a name="item_route"></a>

####item_route####

<dl>
<dt>Arguments</dt>
<dd><code>name</code> </dd>
<dd><code>stackSize</code> </dd>
</dl>

