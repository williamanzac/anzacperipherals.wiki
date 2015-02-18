This block allows you to store recipes on its internal HDD. The interface is similar to that of a vanilla crafting table. This block is only usable when connected to a Computer. You must have all the items required for the recipe and they are consumed when storing the recipe.The [`recipe_changed`](#recipe_changed) event is fired when a valid recipe has been defined. To save the recipe you need to call the [`storeRecipe()`](#storeRecipe()) method from a connected Computer.The [`getRecipe(id)`](#getRecipe(id)) method can be used to load a recipe in to a variable. That variable can then be used to [`Workbench.setRecipe(recipe)`](Workbench#setRecipe(recipe)) on a connected [`Workbench`](Workbench) .


##API##
<dl>
<dt>Peripheral Type</dt>
<dd>recipestorage</dd>
</dl>

###Method Summary###
<table>
<tr>
<th>Method</th>
<th>Description</th>
</tr>
<tr>
<tr>
<td><a href="#getRecipe(id)"><code>getRecipe(id)</code></a></td>
<td></td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#getRecipeNames()"><code>getRecipeNames()</code></a></td>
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
<td><a href="#removeRecipe(name)"><code>removeRecipe(name)</code></a></td>
<td></td>
</tr>
</tr>
<tr>
<tr>
<td><a href="#storeRecipe()"><code>storeRecipe()</code></a></td>
<td></td>
</tr>
</tr>
</table>

###Method Details###
<a name="getRecipe(id)"></a>
<code>recipe getRecipe(id)</code>

<dl>
<dt>Parameters</dt>
<dd><code>id</code> </dd>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="getRecipeNames()"></a>
<code>list getRecipeNames()</code>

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

<a name="removeRecipe(name)"></a>
<code>boolean removeRecipe(name)</code>

<dl>
<dt>Parameters</dt>
<dd><code>name</code> </dd>
<dt>Returns</dt>
<dd></dd>
</dl>

<a name="storeRecipe()"></a>
<code>boolean storeRecipe()</code>

<dl>
<dt>Returns</dt>
<dd></dd>
</dl>

