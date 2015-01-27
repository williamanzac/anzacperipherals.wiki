This block allows you to craft items via a connected computer. The interface has a crafting area that can only be set via a connected Computer, it also has an internal input and output cache. This block is only usable when connected to a Computer. Use the [`setRecipe(recipe)`](#setRecipe(recipe)) method to set the desired item to craft. The required items can be injected in to the internal cache or you can manually input the items. Use the [`craft()`](#craft()) method to craft the item. The crafted item will automatically go in to the output cache. This peripheral should ignore item metadata of the supplied input items.


##API##
<dl>
<dt>Peripheral Type</dt>
<dd>workbench</dd>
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
<td><a href="#contents()"><code>contents()</code></a> Will return a table with the [`ItemStack`](ItemStack) of each item in the internal cache.</td>
</tr>
</tr>
<tr>
<tr>
<td></td>
<td><a href="#craft()"><code>craft()</code></a> Will try and craft one unit of the specified recipe.</td>
</tr>
</tr>
<tr>
<tr>
<td>recipe</td>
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
<td><a href="#hasSpace()"><code>hasSpace()</code></a> </td>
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
<td>boolean</td>
<td><a href="#setRecipe(recipe)"><code>setRecipe(recipe)</code></a> Will set the current recipe for this peripheral.</td>
</tr>
</tr>
</table>

###Event Summary###
* [crafted](#crafted)

###Method Detail###
<a name="clear()"></a>

####clear####
Clears the current recipe.

<a name="contents()"></a>

####contents####
Will return a table with the [`ItemStack`](ItemStack) of each item in the internal cache.
<dl>
<dt>Returns</dt>
<dd>A table of the internal contents.</dd>
</dl>

<a name="craft()"></a>

####craft####
Will try and craft one unit of the specified recipe. The [`crafted`](#crafted) event will be fired if successful.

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

<a name="hasSpace()"></a>

####hasSpace####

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

<a name="setRecipe(recipe)"></a>

####setRecipe####
Will set the current recipe for this peripheral.
<dl>
<dt>Parameters</dt>
<dd><code>recipe</code> a table containing the definition of the recipe. The recipe can also be obtained from a connected [`RecipeStorage`](0RecipeStorage.md) using the [`RecipeStorage.getRecipe(name)`](0RecipeStorage.md#getRecipe(name)) method.</dd>
<dt>Returns</dt>
<dd> `true` if the recipe was successfully defined.</dd>
</dl>


###Event Detail###

<a name="crafted"></a>

####crafted####

<dl>
<dt>Arguments</dt>
<dd><code>name</code> </dd>
<dd><code>stackSize</code> </dd>
</dl>

