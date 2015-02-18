This block allows you to craft items via a connected computer. The interface has a crafting area that can only be set via a connected Computer, it also has an internal input and output cache. This block is only usable when connected to a Computer. Use the [`setRecipe(recipe)`](#setRecipe(recipe)) method to set the desired item to craft. The required items can be injected in to the internal cache or you can manually input the items. Use the [`craft()`](#craft()) method to craft the item. The crafted item will automatically go in to the output cache. This peripheral should ignore item metadata of the supplied input items.


##API##
<dl>
<dt>Peripheral Type</dt>
<dd>workbench</dd>
</dl>

###Method Summary###
<table>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<tr>
<td><a href="#clear()"><code>clear()</code></a></td>
<td>Clears the current recipe.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#contents()"><code>contents()</code></a></td>
<td>Will return a table with the [`ItemStack`](ItemStack) of each item in the internal cache.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#craft()"><code>craft()</code></a></td>
<td>Will try and craft one unit of the specified recipe.</td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#getRecipe()"><code>getRecipe()</code></a></td>
<td></td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#hasIngredients()"><code>hasIngredients()</code></a></td>
<td></td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#hasSpace()"><code>hasSpace()</code></a></td>
<td></td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#hasValidRecipe()"><code>hasValidRecipe()</code></a></td>
<td></td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#setRecipe(recipe)"><code>setRecipe(recipe)</code></a></td>
<td>Will set the current recipe for this peripheral.</td>
</tr>
</tr>
</table>

###Method Details###
<a name="clear()"></a>
<code>clear()</code>
Clears the current recipe.

<a name="contents()"></a>
<code>table contents()</code>
Will return a table with the [`ItemStack`](ItemStack) of each item in the internal cache.
<dl>
<dt>Returns</dt>
<dd>A table of the internal contents.</dd>
</dl>

<a name="craft()"></a>
<code>craft()</code>
Will try and craft one unit of the specified recipe. The [`crafted`](#crafted) event will be fired if successful.

<a name="getRecipe()"></a>
<code>recipe getRecipe()</code>

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="hasIngredients()"></a>
<code>boolean hasIngredients()</code>

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="hasSpace()"></a>
<code>boolean hasSpace()</code>

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="hasValidRecipe()"></a>
<code>boolean hasValidRecipe()</code>

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="setRecipe(recipe)"></a>
<code>boolean setRecipe(recipe)</code>
Will set the current recipe for this peripheral.
<dl>
<dt>Parameters</dt>
<dd><code>recipe</code> a table containing the definition of the recipe. The recipe can also be obtained from a connected [`RecipeStorage`](RecipeStorage) using the [`RecipeStorage.getRecipe(id)`](RecipeStorage#getRecipe(id)) method.</dd>
<dt>Returns</dt>
<dd> `true` if the recipe was successfully defined.</dd>
</dl>

