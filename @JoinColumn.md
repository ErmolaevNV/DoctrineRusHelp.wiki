### @JoinColumn

Эта аннотация используется в контексте отношений в полях @ManyToOne, @OneToOne и в контексте @JoinTable, вложенных в @ManyToMany. Если эта аннотация или оба имени и referencedColumnName отсутствуют, они будут вычислены с учетом имени Поля и текущей стратегии именования

#### Optional attributes:
**name**: имя столбца, содержащего идентификатор внешнего ключа для этого отношения. В контексте @JoinTable он указывает имя столбца в таблице join.

**referencedColumnName**: имя идентификатора первичного ключа, который используется для соединения этого отношения. По умолчанию используется id.

**unique**: определяет, является ли это отношение исключительным между затронутыми сущностями и должно ли оно применяться на уровне ограничений базы данных. По умолчанию используется значение false.

**nullable**: Может ли быть данном поле иметь значение Null

**onDelete**: Cascade Action (Database-level)

**columnDefinition**: DDL SQL snippet that starts after the column name and specifies the complete (non-portable!) column definition. This attribute enables the use of advanced RMDBS features. Using this attribute on @JoinColumn is necessary if you need slightly different column definitions for joining columns, for example regarding NULL/NOT NULL defaults. However by default a "columnDefinition" attribute on @Column also sets the related @JoinColumn's columnDefinition. This is necessary to make foreign keys work.

---
Пример связи:
https://github.com/ErmolaevNV/DoctrineRusHelp/blob/master/Examples/ManyToOneBidirectional.php