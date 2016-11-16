> Reflection enables the ability to examine the associations and aggregations of Active Record classes and objects. 

The internal `ActiveRecord::Reflection` is filtered to form a hash object.

```
<association_name>: {
  class_name: <model_class_name>,
  association_type: [:has_one | :has_many | :belongs_to | :through ],
  polymorphic: [ true | nil | <polymorphic_name> ],
  foreign_key: <id???>,
  join_table: [ nil | <join_table_name> ],
  choose_by: <attribute_name>,
  rename: <association_name>,
  attributes: <attribute_names>
}
```