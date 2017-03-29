### Research (MER)

CREATE TABLE tinder_usage (
  id integer primary key,
  description text
);

INSERT INTO tinder_usage(id, description) VALUES (1, 'Uso');
INSERT INTO tinder_usage(id, description) VALUES (1, 'Não uso. Mas já usei');
INSERT INTO tinder_usage(id, description) VALUES (1, 'Nunca usei');

CREATE TABLE research (
  id serial primary key,
  name text,
  surname text,
  tinder_usage integer references tinder_usage(id),
  tinder_highlight text,
  tinder_lowlight text,
  tcc_grade smallint,
  tcc_comments text,
  test bit
);

/* campo 'test' apenas para ter a possibilidade de input de dados teste,
 sem que isso precise influenciar em algum "dado estatístico" futuro que
 iremos fazer */