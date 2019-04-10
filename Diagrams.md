![GumTree API](https://g.gravizo.com/svg?
@startuml
interface Tree {
  Node getRoot();
}

interface Node {
  Symbol getSymbol();
  String getLabel();
}
@enduml
)