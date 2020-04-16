### @ManyToOne

Аннотация описывающая связь Многие к одному

#### Required attributes:
**targetEntity**: FQCN(полное имя) целевого объекта. Может состоять только из именем класса, если оба класса находятся в одном и том же пространстве имен. ВАЖНО: нет обратной косой черты!

#### Optional attributes:

**cascade**: Cascade Option

**fetch**: One of LAZY or EAGER

**inversedBy**:  атрибут inversedBy обозначает поле в объекте, являющемся обратной стороной отношения.

---
Пример связи:
https://github.com/ErmolaevNV/DoctrineRusHelp/blob/master/Examples/ManyToOne_OneToMany.php