### Scala Quasiquotes

* Remember to import reverse libraries 

```
val universe: scala.reflect.runtime.universe.type = scala.reflect.runtime.universe
import universe._
```


### Spark Catalyst

[deep dive into spark sql's catalyst optimizer](https://databricks.com/blog/2015/04/13/deep-dive-into-spark-sqls-catalyst-optimizer.html)

> At its core, Catalyst contains a general library for representing trees and applying rules to manipulate them

**Tree** : The main data type in Catalyst is a tree composed of node objects. Each node has a node type and zero or more children. New node types are defined in Scala as subclasses of the TreeNode class.

**Rules** : Trees can be manipulated using rules, which are functions from a tree to another tree. 

> On top of this framework, we have built libraries specific to relational query processing (e.g., expressions, logical query plans), and several sets of rules that handle different phases of query execution: **analysis**, **logical optimization**, **physical planning**, and **code generation** to compile parts of queries to Java bytecode.