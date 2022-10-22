Welcome to the mathmesh wiki!

 let finalVertices = {positions:[],indices:[]};
        let aggreIndex = 0;

        for (let i = 0; i < vertexArr.length; i++) {
            const vert = vertexArr[i];
            const vertIndixes = vertexArr[i].indices;
            const vertPositions = vertexArr[i].positions;
            for (let j=0;j<vertIndixes.length;j++)
            {
                finalVertices.indices.push(vertIndixes[j]+aggreIndex);
            }
            for (let j=0;j<vertPositions.length;j++)
            {
                finalVertices.positions.push(vertPositions[j]);
            }
            aggreIndex = aggreIndex + lodash.max(vertIndixes)+1;


            
            
        }

        return finalVertices;