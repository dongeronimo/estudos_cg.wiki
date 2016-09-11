Isso aqui é um programa mínimo para saber se a glut está funcionando:
Ele exibe um quadrado branco na tela.
`#include <iostream>`
`#include <string>`
`#include <GL\glew.h>`
`#include <GL\freeglut.h>`
`using namespace std;`
`void initResources()`
`{`
	`//Criaçao do vertex shader.`
	`GLint compile_ok = GL_FALSE, link_ok = GL_FALSE;`
	`GLuint vs = glCreateShader(GL_VERTEX_SHADER);`
	`const char *vs_source =`
		`//"#version 100\n"  // OpenGL ES 2.0`
		`"#version 120\n"  // OpenGL 2.1`
		`"attribute vec2 coord2d;                  "`
		`"void main(void) {                        "`
		`"  gl_Position = vec4(coord2d, 0.0, 1.0); "`
		`"}";`
	`glShaderSource(vs, 1, &vs_source, NULL);`
	`glCompileShader(vs);`
	`glGetShaderiv(vs, GL_COMPILE_STATUS, &compile_ok);`
	`if (!compile_ok) `
	`{`
		`cerr << "erro" << endl;`
	`}`
	`//Criação do fragment shader`
	`GLuint fs = glCreateShader(GL_FRAGMENT_SHADER);`
	`const char *fs_source =`
		`//"#version 100\n"  // OpenGL ES 2.0`
		`"#version 120\n"  // OpenGL 2.1`
		`"void main(void) {        "`
		`"  gl_FragColor[0] = 0.0; "`
		`"  gl_FragColor[1] = 0.0; "`
		`"  gl_FragColor[2] = 1.0; "`
		`"}";`
	`glShaderSource(fs, 1, &fs_source, NULL);`
	`glCompileShader(fs);`
	`glGetShaderiv(fs, GL_COMPILE_STATUS, &compile_ok);`
	`if (!compile_ok)`
		`cerr << "erro" << endl;`
	`GLuint program;`
	`program = glCreateProgram();`
	`glAttachShader(program, vs);`
	`glAttachShader(program, fs);`
	`glLinkProgram(program);`
	`glGetProgramiv(program, GL_LINK_STATUS, &link_ok);`
	`if (!link_ok) {`
		`cerr << "Erro em glLinkProgram" << endl;`
	`}`
`}`

`void idle()`
`{`

`}`

`void keyboard(unsigned char key, int x, int y)`
`{`

`}`

`void reshape(int w, int h)`
`{`

`}`

`void display(void)`
`{`
	`glClear(GL_COLOR_BUFFER_BIT);`
	`glBegin(GL_POLYGON);`
	`glVertex3f(0.0, 0.0, 0.0);`
	`glVertex3f(0.1, 0.0, 0.0);`
	`glVertex3f(0.1, 0.1, 0.0);`
	`glVertex3f(0.0, 0.1, 0.0);`
	`glEnd();`
	`glFlush();`
	`glutSwapBuffers();`
`}`
`//Função principal do programa.`
`int main(int argc, char *argv[])`
`{`
	`glutInit(&argc, argv);`
	`glutInitDisplayMode(GLUT_DEPTH | GLUT_DOUBLE | GLUT_RGBA);`
	`glutInitWindowPosition(0, 0);`
	`glutInitWindowSize(500, 500);`
	`glutCreateWindow("NeHe02 - First Polygons");`
	`//tenta iniciar a glew`
	`GLenum glError = glewInit();`
	`if (glError != GLEW_OK)`
	`{`
		`const GLubyte* _err = glewGetErrorString(glError);`
		`std::string str((char*)_err);`
		`std::cerr << "Erro na inicialização da GLEW:" << str << std::endl;`
		`return EXIT_FAILURE;`
	`}`
	`glutDisplayFunc(display);`
	`glutReshapeFunc(reshape);`
	`glutKeyboardFunc(keyboard);`
	`glutIdleFunc(idle);`
	`glutMainLoop();`

	`return EXIT_SUCCESS;`
`}`