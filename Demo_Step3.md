# Transformation Rules Behind POLCA

POLCA’s key strength consists in the ability to transform dataflow graphs by exploiting the mathematical nature of the application: mathematical formulas can be expressed and evaluated in different ways which impacts on the algorithm and hence the data flow. A typical example can be found in map-reduce steps, though POLCA allows for more complex transformations too. In the following we illustrate how POLCA transforms the n-Body code of this example:

Given the annotated code:

```
void bodyForce(Triple *pos,Triple *vel, float dt, int n) {
  #pragma polca func zipWith UpdV pos vel vel;
  for (int i = 0; i < n; i++) 
    #pragma polca def UpdV;
    #pragma polca input pos[i] vel[i];
    #pragma polca output vel[i]; {
    float Fx = 0.0f;
    float Fy = 0.0f;
    float Fz = 0.0f;
    
    #pragma polca func foldl IncrF (Fx,Fy,Fz) pos (Fx,Fy,Fz);
    for (int j = 0; j < n; j++) 
      #pragma polca def IncrF;
      #pragma polca input (Fx,Fy,Fz) pos[j];
      #pragma polca output (Fx,Fy,Fz); {
      float dx = pos[j].x - pos[i].x;
      float dy = pos[j].y - pos[i].y;
      float dz = pos[j].z - pos[i].z;
      float distSqr = dx*dx + dy*dy + dz*dz + SOFTENING;
      float invDist = 1.0f / sqrtf(distSqr);
      float invDist3 = invDist * invDist * invDist;

      Fx = Fx + invDist3*dx;
      Fy = Fy + invDist3*dy;
      Fz = Fz + invDist3*dz; }

    vel[i].x = vel[i].x + dt*Fx;
    vel[i].y = vel[i].y + dt*Fy;
    vel[i].z = vel[i].z + dt*Fz; } }

void integrate(Triple *pos,Triple *vel, float dt, int n) {
  #pragma polca func zipWith UpdP pos vel pos;
  for (int i = 0 ; i < n; i++) 
    #pragma polca def UpdP;
    #pragma polca input pos[i] vel[i];
    #pragma polca output pos[i]; {
    pos[i].x = pos[i].x + vel[i].x*dt;
    pos[i].y = pos[i].y + vel[i].y*dt;
    pos[i].z = pos[i].z + vel[i].z*dt; } }

int main(const int argc, const char** argv) {
  for (int iter = 1; iter <= nIters; iter++) {
    bodyForce(pStruct,vStruct,dt,nBodies);
    integrate(pStruct,vStruct,dt,nBodies); } }
```

We can identify the following main repetition structures:

**map f xs**

![map](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/transf_map.png)

**zipWith (*) xs ys**

![zipWith](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/transf_zipwith.png)

**foldl (*) a xs**

![foldl](https://github.com/polca-project/polca-toolbox/blob/master/__misc__/img/trans_foldl.png)