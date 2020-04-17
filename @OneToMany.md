### @OneToMany

Аннотация описывающая связь 1 к N

#### Required attributes:
**targetEntity**: FQCN(полное имя) целевого объекта. Может состоять только из именем класса, если оба класса находятся в одном и том же пространстве имен. ВАЖНО: нет обратной косой черты!

#### Optional attributes:

**cascade**: Cascade Option

**fetch**: One of LAZY, EXTRA_LAZY or EAGER.

**orphanRemoval**: Boolean значение. Указывает на то, следует ли Doctrine удалять несвязанные записи в таблице, по умолчанию false

**mappedBy**: эта опция указывает на имя свойства для targetEntity, который является стороной-владельцем этого отношения. Обязательный атрибут для обратной стороны отношений.

**indexBy**: Индексируйте коллекцию по полю в целевом объекте.

---
Пример связи:
https://github.com/ErmolaevNV/DoctrineRusHelp/blob/master/Examples/ManyToOneBidirectional.php