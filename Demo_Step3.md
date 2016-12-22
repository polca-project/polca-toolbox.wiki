# Transformation Rules Behind POLCA

POLCA’s key strength consists in the ability to transform dataflow graphs by exploiting the mathematical nature of the application: mathematical formulas can be expressed and evaluated in different ways which impacts on the algorithm and hence the data flow. A typical example can be found in map-reduce steps, though POLCA allows for more complex transformations too. In the following we illustrate how POLCA transforms the n-Body code of this example:

Given the annotated code:

```
void bodyForce(Triple *pos,Triple *vel, float dt, int n) f
for (int i = 0; i < n; i++) f
float Fx = 0.0f;
float Fy = 0.0f;
float Fz = 0.0f;
for (int j = 0; j < n; j++) f
float dx = pos[j].x - pos[i].x;
float dy = pos[j].y - pos[i].y;
float dz = pos[j].z - pos[i].z;
float distSqr = dx*dx + dy*dy + dz*dz + SOFTENING;
float invDist = 1.0f / sqrtf(distSqr);
float invDist3 = invDist * invDist * invDist;
Fx = Fx + invDist3*dx;
Fy = Fy + invDist3*dy;
Fz = Fz + invDist3*dz; g
vel[i].x = vel[i].x + dt*Fx;
vel[i].y = vel[i].y + dt*Fy;
vel[i].z = vel[i].z + dt*Fz; g g
void integrate(Triple *pos,Triple *vel, float dt, int n) f
for (int i = 0 ; i < n; i++) f
pos[i].x = pos[i].x + vel[i].x*dt;
pos[i].y = pos[i].y + vel[i].y*dt;
pos[i].z = pos[i].z + vel[i].z*dt; g g
int main(const int argc, const char** argv) f
for (int iter = 1; iter <= nIters; iter++) f
bodyForce(pStruct,vStruct,dt,nBodies);
integrate(pStruct,vStruct,dt,nBodies); g g
```