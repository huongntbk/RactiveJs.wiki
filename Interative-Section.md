Hướng dẫn sử dụng vòng lặp trong RactiveJs cũng như thay đổi dữ liệu
Ex:

.html
<div id="target"></div>

<script id="template" type="text/ractive">
	<table>
	  <tr>
	    <th>Superhero name</th>
	    <th>Real name</th>
	    <th>Superpower</th>
	  </tr>
	
	  {{#each superheroes}} //vòng lặp trong Ractivejs
	    <tr>
	      <td><a href='{{info}}'>{{name}}</a></td>
	      <td>{{realname}}</td>
	      <td>{{power}}</td>
	    </tr>
	  {{/each}}
	</table>
</script>

.script
var ractive, xmen;

// define our superheroes
xmen = [
  { name: 'Nightcrawler', realname: 'Wagner, Kurt',     power: 'Teleportation',    info: 'http://www.superherodb.com/Nightcrawler/10-107/' },
  { name: 'Cyclops',      realname: 'Summers, Scott',   power: 'Optic blast',      info: 'http://www.superherodb.com/Cyclops/10-50/' },
  { name: 'Rogue',        realname: 'Marie, Anna',      power: 'Absorbing powers', info: 'http://www.superherodb.com/Rogue/10-831/' },
  { name: 'Wolverine',    realname: 'Howlett, James',   power: 'Regeneration',     info: 'http://www.superherodb.com/Wolverine/10-161/' }
];

ractive = new Ractive({
  target: '#target',
  template: '#template',
  data: { superheroes: xmen }
});
ractive.set( 'superheroes[1].power', 'Martial arts' ); //thay đổi dữ liệu 
ractive.set( 'superheroes.3.power', 'Enhanced senses' );



Ngoài ra RactiveJs còn introduce index reference
{{#each list: num}}
  <!-- inside here, {{num}} is the index -->
{{/each}}

- Có thể sử dụng ractive.set(): để thêm dữ liệu vào 1 list đã tồn tại.
var index = ractive.get( 'superheroes' ).length;
Ex: ractive.set( 'superheroes[' + index + ']', newSuperhero );

 Tuy nhiên nó không phải là một ý tưởng hay, vì vậy có thể sử dụng ractive.update() để đảm bảo rằng dữ liệu sẽ được update
xmen[ xmen.length ] = newSuperhero;
Ex: ractive.update( 'superheroes' );

Tuy nhiên có 1 cách thân thiện hơn để làm viêc với mảng đó là ractivejs cung cấp một số các phương thức để làm việc với mảng như: push, pop, shift, unshift, splice, sort and reverse
Ex: ractive.push( 'superheroes', newSuperhero );

Và add dữ liệu mới vào 
ex: var newSuperhero = {
  name: 'Storm',
  realname: 'Monroe, Ororo',
  power: 'Controlling the weather',
  info: 'http://www.superherodb.com/Storm/10-135/'
};

Chúng ta có thể thêm phương thức sort vào header column:
.html
<th class='sortable' on-click='@.sort("name")'>Superhero name</th>
<th class='sortable' on-click='@.sort("realname")'>Real name</th>
<th class='sortable' on-click='@.sort("power")'>Superpower</th>

.script
ractive = new Ractive({
  target: '#target',
  template: '#template',
  data: { superheroes: xmen },
  sort: function( column ) {
  	alert( 'Sorting by' + column )
  }
});

@.sort("name") ~ @this.sort("name")

Sắp xếp column
.html
<div id="target"></div>

<script id="template" type="text/ractive">
	<table>
	  <tr>
	  	<th>#</th>
	    <th class="sortable" class-sorted="sortColumn === 'name'" on-click="@.sort('name')">Superhero name</th>
	    <th class="sortable" class-sorted="sortColumn === 'realname'" on-click="@.sort('realname')">Real name</th>
	    <th class="sortable" class-sorted="sortColumn === 'power'" on-click="@.sort('power')">Superpower</th>
	  </tr>
	
	  {{#each sort( superheroes ): num}}
	    <tr>
	    	<td>{{num + 1}}</td>
	      <td><a href='{{info}}'>{{name}}</a></td>
	      <td>{{realname}}</td>
	      <td>{{power}}</td>
	    </tr>
	  {{/each}}
	</table>
</script>

.script
var ractive, xmen;

// define our superheroes
xmen = [
  { name: 'Nightcrawler', realname: 'Wagner, Kurt',     power: 'Teleportation',    info: 'http://www.superherodb.com/Nightcrawler/10-107/' },
  { name: 'Cyclops',      realname: 'Summers, Scott',   power: 'Optic blast',      info: 'http://www.superherodb.com/Cyclops/10-50/' },
  { name: 'Rogue',        realname: 'Marie, Anna',      power: 'Absorbing powers', info: 'http://www.superherodb.com/Rogue/10-831/' },
  { name: 'Wolverine',    realname: 'Howlett, James',   power: 'Regeneration',     info: 'http://www.superherodb.com/Wolverine/10-161/' }
];

ractive = new Ractive({
  target: '#target',
  template: '#template',
  data: {
  	superheroes: xmen,
  	sortColumn: 'name',
  	sort: function( array ) {
  		// grab the current sort column
  		var column = this.get( 'sortColumn' );
  	
	  	// clone the array so as not to modify the underlying data
	  	var arr = array.slice();
	  	
	  	return arr.sort( function( a, b ) {
	  		return a[ column ] < b[ column ] ? -1 : 1;
	  	});
  	}
  },
  sort: function( column ) {
  	// update the sort column
  	this.set('sortColumn', column);
  }
});
